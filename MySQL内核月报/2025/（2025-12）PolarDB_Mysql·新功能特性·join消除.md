# （2025/12）PolarDB Mysql · 新功能特性 · join消除

## PolarDB Mysql · 新功能特性 · join消除

Author: 陈江(恬泰)

## 概述

JOIN 是关系数据库中最基本的操作之一。根据类型的不同，可以将 JOIN 分为 INNER JOIN、OUTER JOIN，OUTER JOIN 可以进一步分为 LEFT OUTER JOIN、RIGHT OUTER JOIN 和 FULL OUTER JOIN。
对于 INNER JOIN，MySQL 中的优化器已有的优化方式是通过 greedy search 找到较优的 JOIN 顺序以提升查询性能。但是如果可以通过一定规则在不影响查询结果的情况下将不必要的 JOIN 消除，那么则可以完全避免一些 JOIN 操作。
对于 OUTER JOIN，除了 FULL OUTER JOIN，其余的两种 OUTER JOIN 都不具备交换性，因此无法像 INNER JOIN 一样通过交换顺序获取更好的性能。MySQL 已有的一些规则可以通过把 OUTER JOIN 转化为 INNER JOIN，这样就可以获取 JOIN 的交换性，以搜索更好的 JOIN 顺序。但是， MySQL 已有的转换规则不是很全面，一些可以将 OUTER JOIN 优化为 INNER JOIN 的 case 并没有覆盖到。
本文主题是 JOIN 消除（JOIN Elimination），包括 INNER JOIN 的消除和 OUTER JOIN 的消除。我们为polardb新增了诺干条消除规则，做到应消尽消，大幅领先于其他厂商的mysql系产品。

## 产品功能

连接（JOIN）消除已上线，在MySQL 8.0.2，且修订版本需为8.0.2.2.31中已灰度发布。
举个优化的例子，更加直观

```
SET SESSION join_elimination_mode = 'ON';
#####c表被完全消除掉了
EXPLAIN SELECT o.*, c.* FROM orders o LEFT JOIN customers c ON FALSE;
==》
select o.* ,NULL AS `customer_id`,NULL AS `customer_name` from `testdb`.`orders` `o`

```
