# （2025/12）PolarDB Mysql · 新功能特性 · groupby/orderby消除

## PolarDB Mysql · 新功能特性 · groupby/orderby消除

Author: 陈江(恬泰)

## 前提条件

集群版本需为PolarDB MySQL引擎8.0版本，Revision version为8.0.2.2.33及以上

您可以通过查询版本号确认集群版本。

## 背景信息

在 SQL 查询执行过程中，groupby 算子通常通过排序或哈希去重实现，带来显著的 CPU 和内存开销。然而，在某些情况下，即使未显式去重，查询结果也天然具有唯一性（如主键关联、函数依赖等）。
本优化功能利用 函数依赖（Functional Dependency），在查询优化阶段识别出 groupby列的值已经唯一，自动消除冗余的 groupby算子，从而提升执行效率，降低资源消耗。

## 原理

  
- fd：函数依赖，如果y=f(x),我们称之为x->y（x决定y）或者y函数依赖于x

    
      如果order list里面有GroupBy/OrderBy x,y 可以简化成GroupBy/OrderBy x.
    

  
  
- 如果groupby列在join结果集中已经具有唯一性，则可直接消除groupby算子

## 使用方法

  
- 通过系统参数groupby_elimination_mode开启groupby消除功能。
  
- 通过系统参数orderby_elimination_mode开启orderby消除功能。

  
    
      参数名称
      级别
      描述
    
  
  
    
      groupby_elimination_mode
      Global、Session
      取值范围：- ON：开启该功能- REPLICA_ON（默认值）：只在RO节点开启该功能- OFF: 关闭该功能
    
    
      orderby_elimination_mode
      Global、Session
      取值范围：- ON：开启该功能- REPLICA_ON（默认值）：只在RO节点开启该功能- OFF: 关闭该功能
    
  

## 适用范围

  
- 如果groupby列具有唯一性，那么可以消除groupby
  
- 如果groupby列都是常量，那么可以消除groupby，并添加LIMIT 1
  
- 如果存在x->y，则groupby/orderby x,y可化简为 groupby/orderby x
  
- 如果orderby列都是常量，那么可以消除orderby

## 优化场景示例

  
- a是const，添加limit 1 可去掉distinct算子

```
SELECT a, b, 1, a + b FROM t1 WHERE a = 1 AND b = 1 group by a, b, 1, a + b;
=>
SELECT a, b, 1, a + b FROM t1 WHERE a = 1 AND b = 1 limit 1;

```
