# （2025/01）PlarDB MySQL · 功能特性 · EXPLAIN DDL

## PlarDB MySQL · 功能特性 · EXPLAIN DDL

Author: yinggang.zyg

功能介绍

在MySQL生态中，DDL操作非常复杂，不仅耗时长、消耗硬件资源，而且涉及锁表操作，若操作不当可能会影响正常业务，甚至造成灾难性后果。此外，不同的DDL操作具有不同的执行特点，例如，添加字段不需要重建表，通常可以在秒级内完成，而修改字段类型则需要全表重建，并且在执行期间无法进行写操作。

为了帮助您深入了解和评估执行DDL所需的各方面信息，例如当前是否存在锁冲突、DDL操作是否需要重建表等，PolarDB MySQL版新增提供了EXPLAIN DDL功能。与EXPLAIN SQL类似，您可以在执行DDL前对DDL语句进行EXPLAIN，从而获取DDL操作的执行细节。

适用版本：
PolarDB MySQL版8.0.2版本且修订版本为8.0.2.2.27及以上。

使用说明

## 相关参数

开启loose_polar_max_collect_thd_num_in_explain_ddl参数即可。

  
    
      参数名
      级别
      说明
       
    
  
  
    
      loose_polar_enable_explain_ddl
      GLOBAL/SESSION
      ON
      OFF：总开关。控制是否开启EXPLAIN DDL功能。
    
    
      loose_polar_max_collect_thd_num_in_explain_ddl
      GLOBAL/SESSION
[1, 512]
      控制收集的潜在MDL阻塞线程的数目。
       
    
  

## 使用如下语法即可：

```
{ EXPLAIN | DESCRIBE | DESC } 	ALTER TABLE ...

```
