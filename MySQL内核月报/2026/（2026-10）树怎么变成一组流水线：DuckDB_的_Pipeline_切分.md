# （2026/10）树怎么变成一组流水线：DuckDB 的 Pipeline 切分

## 树怎么变成一组流水线：DuckDB 的 Pipeline 切分

Author: 杨泽(勉仁)

本文拆解 DuckDB 执行器启动前的第一道工序：把一棵 PhysicalOperator 树切成一组可并行的 pipeline，并在切分的同时定下它们之间的先后顺序。

  
插播一个广告：PolarDB PostgreSQL 的 分析引擎 基于 DuckDB，同时提供了[列存索引（向量化引擎）](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/introduction-to-the-vectorization-engine)和[云原生 DuckDB 列存表](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/what-is-a-cloud-native-duckdb-columnar-table)。本文拆解的这道“树变流水线”的切分工序，正是这些特性上每条分析查询执行前的必经之路。

## 0 结论

物理计划是一棵树，pipeline 是一条线性链。执行器启动前要做的第一件事，就是把树变成一组链，并记下链与链之间的先后顺序。

这道工序的规则可以压缩成三条：

  
- 切分点是 IsSink() 为true的算子，也就是阻塞算子。同一个算子对象会在相邻两条链里担任不同角色：对上游那条链是 source，对下游那条链是 sink。
  
- 切分规则不在一个集中的切分器里，而由算子自己实现。PhysicalOperator::BuildPipelines 是虚函数，基类给出源/切分/流式三条路径，join、union、CTE 算子各自override。
  
- 依赖是在递归下降切分的过程中顺手登记的，不是事后分析出来的。它跟随树的递归结构生成，因此天然无环。

切分产物里没有任何并行度信息。一条 pipeline 用几个线程跑，计划里不写，要到运行期才决定——这正是上一篇文章讲的 morsel-driven 与 plan-driven 的区别。

## 1 从 SQL 到 Pipeline：形态转换

!/monthly/pic/202610/mianren_images/fig-02-1-sql2pipeline.png

图 1 从 SQL 文本到一组 Pipeline：最后一步 MetaPipeline::Build 是本文的主题

要做这层转换，是因为并行的边界并不落在树的分叉上，而落在阻塞算子上。一条纯流式的链上，数据从 source 一路流到 sink，中途不需要全局同步，N 个线程可以同时开跑；而阻塞算子必须等下方全部算完才能向上供数，这个等待跨不过去。于是”两个阻塞点之间的最大连续区间”就成了一个天然的切分单位，也就是 pipeline。

入口在 Executor::InitializeInternal：

```
// src/parallel/executor.cpp:392-396
// 构建 pipeline，并把它们“就绪”
PipelineBuildState state;
auto root_pipeline = make_shared_ptr<MetaPipeline>(*this, state, nullptr);
root_pipeline->Build(*physical_plan);
root_pipeline->Ready();

```
