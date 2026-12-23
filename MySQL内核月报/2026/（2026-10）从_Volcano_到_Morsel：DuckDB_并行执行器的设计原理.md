# （2026/10）从 Volcano 到 Morsel：DuckDB 并行执行器的设计原理

## 从 Volcano 到 Morsel：DuckDB 并行执行器的设计原理

Author: 杨泽(勉仁)

本文结合 Morsel-Driven Parallelism 论文（Leis 等，SIGMOD 2014，源自 HyPer），拆解 DuckDB 并行执行器的设计：它的并行模型出自何处、为何长成今天这个形态。

  
插播一个广告：PolarDB PostgreSQL 的 分析引擎 基于 DuckDB，同时提供了[列存索引（向量化引擎）](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/introduction-to-the-vectorization-engine)和[云原生 DuckDB 列存表](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/what-is-a-cloud-native-duckdb-columnar-table)。本文拆解的这套并行执行器，正是这些特性背后的分析引擎底座。

## 0 结论

一条分析查询要在几十上百个核上跑起来，执行器必须回答两个问题：并行度定为多少，数据怎么分给各个线程。DuckDB 与传统关系型引擎在这两个问题上给出了不同的答案。

DuckDB 的并行执行器是 Morsel-Driven Parallelism（Leis 等，SIGMOD 2014，源自 HyPer）的工程实现，而不是 Volcano + Exchange 的并行化改造。 两者的结构差异体现在三个方面（右两列给出 DuckDB 的具体代码与运行行为）：

  
    
      判据
      Volcano + Exchange
      DuckDB
    
  
  
    
      并行度是否写入执行计划
      是。优化器在编译期确定 DOP 并编码进计划
      否。物理计划中不含线程数信息，MaxThreads() 在运行期计算
    
    
      数据如何分配给线程
      编译期静态分区，线程与分片绑定
      运行期动态领取，任务从全局游标取下一个 row group
    
    
      任务能否更换执行线程
      不能。一个线程处理一个分片直到结束
      能。执行片段结束后携带全部状态回队列，可由另一个 worker 续跑
    
  

模型形态由四个部分组成：

  
- pipeline 事件 DAG——拓扑在编译期确定，负责表达”谁必须先于谁”；
  
- 全局无锁任务队列——执行期动态分配，负责表达”此刻谁来干”；
  
- row group 分片——morsel 的物理实体，负责表达”一次干多少”；
  
- thread-local 中间状态——算子内部无锁累积，负责表达”结果先放哪”。

DuckDB 继承了论文执行模型的核心机制，但未实现其中的 NUMA 感知部分。这一裁剪与它”进程内嵌入式单机分析引擎”的定位一致，第 5 节给出与 HyPer 的逐项对照。

本篇的展开顺序是：

  
- 第 1 节　硬件：并行执行的约束条件发生了什么变化；
  
- 第 2 节　plan-driven：为何是 1990 年代硬件条件下的最优解；
  
- 第 3 节　失配：条件变化后，Exchange 在哪些场景不再适配；
  
- 第 4 节　morsel-driven：用什么机制逐条回应这些场景；
  
- 第 5 节　DuckDB：借鉴了论文调度与领取的核心机制、三层粒度嵌套、任务与分片解耦，裁掉了 per-socket 队列与整套 NUMA 感知（四个机制只剩线程绑核且仅限 glibc 平台）。

## 1 硬件：并行执行模型的约束条件

执行模型的每一次迁移，对应的都是硬件参数表上的变化。Morsel-Driven 所回应的，是 1995 年到论文发表的 2014 年这二十年里的三条曲线。这三条曲线在 2014 年之后没有反转，只是继续外推，因此论文的设计前提到今仍然成立。

### 1.1 三条曲线

核数量级上升。 1995 年一台高端 SMP 服务器有 4—8 个 CPU；2014 年论文的测试机是 4 路 × 8 核，32 物理核 / 64 逻辑核；今天一台云主机远超这个数字。面向云厂商定制的 AMD EPYC（Zen 5）单路即可达 128 物理核 / 256 逻辑核，双路为 256 物理核 / 512 逻辑核；这类定制 SKU 的核密度比零售旗舰更高，而 2022 年的 EPYC 9654（Zen 4，单路 96 核 192 线程）在零售市场已属顶配。并行度从个位数进入三位数，这是后续所有变化的前提。

内存容量上升、单价下降。 1TB 内存从特殊配置变为常规云主机档位，分析型负载的瓶颈由 I/O 转移到 CPU 与内存带宽。

内存墙形成。 CPU 频率与 IPC 的改善速度远高于 DRAM 延迟，一次内存访问的等待从几十个周期变为数百个周期。cache 命中率成为主导变量，”数据离计算多远”从二阶因素变为一阶因素。

三条曲线合并的结果：性能的决定因素由磁盘带宽转移到内存局部性与核间协调效率。而 Volcano/Exchange 模型对这两者都不作表达。

### 1.2 NUMA 的由来：内存控制器进入 CPU die

论文标题中的 NUMA-Aware 不是一个软件概念，而是封装形态变化的直接结果。

早期是 FSB 架构：内存控制器位于主板北桥，所有 CPU 经同一条前端总线访问同一个控制器。这是真正的 UMA——任何 CPU 访问任何地址的延迟一致，代价是总线成为共享瓶颈，CPU 数量一多即出现争用。

Intel 自 Nehalem、AMD 自 Opteron 起，内存控制器（iMC）被集成进 CPU die。带宽问题由此解决：每个 socket 拥有独立的 iMC、独立的内存通道与直连的 DIMM 插槽，socket 越多总带宽越大。代价是内存自此具有归属。

进入封装的只是控制器，内存条仍插在主板插槽上；变的是走线归属——DIMM 插槽被分组，每组只直连某一个 socket。因此所谓”本地内存”指的是插在本 socket 那组通道上的内存条，对端 socket 要取这些数据，请求必须先送到本 socket 的 iMC，再经 UPI 回传。以双路 EPYC Genoa 为例，每 socket 12 个 DDR5 通道，numactl --hardware 里 node 0 / node 1 各自的 size 就是这个分组结果。

!/monthly/pic/202610/mianren_images/fig-1-numa.png

图 1 内存控制器进入 CPU die 之后：同一台机器上的两种内存访问路径

于是同一台机器上出现两种内存访问路径：

  
    
      路径
      延迟量级
      带宽
    
  
  
    
      本地：Core → 本 socket iMC → 本 socket DRAM
      ~80ns
      满带宽
    
    
      远程：Core → UPI/QPI → 对端 iMC → 对端 DRAM
      ~140–200ns
      本地的 1/2 ~ 1/3
    
  

这两个数字由操作系统直接给出：

```
$ numactl --hardware
available: 2 nodes (0-1)
node 0 cpus: 0 1 2 ... 98
node 0 size: 512000 MB
node 1 cpus: 99 100 ... 197
node 1 size: 512000 MB
node distances:
node   0   1
  0:  10  21      ← 本地 10，远程 21，约 2.1 倍
  1:  21  10

```
