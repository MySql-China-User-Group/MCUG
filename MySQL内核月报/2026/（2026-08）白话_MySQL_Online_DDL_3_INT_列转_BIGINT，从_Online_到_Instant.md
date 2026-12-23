# （2026/08）白话 MySQL Online DDL 3: INT 列转 BIGINT，从 Online 到 Instant

## 白话 MySQL Online DDL 3: INT 列转 BIGINT，从 Online 到 Instant

Author: 翊云

## 背景

在上一篇文章《[白话 MySQL Online DDL 2](http://mysql.taobao.org/monthly/2024/12/06/)》中，笔者从代码层面梳理了 MySQL DDL 的执行过程，并且在文章的最后留下了一个问题：INT 列转为 BIGINT 可以不锁表吗？

社区 MySQL 的答案并不理想。虽然 INT 的所有取值都可以使用 BIGINT 表示，整个转换过程不会发生数据溢出，但是社区 MySQL 仍然只能使用 Copy DDL。Copy DDL 会在 Server 层创建临时表，然后逐行读取老表、转换数据并写入新表。为了保证拷贝期间的数据一致性，整个过程不允许并发 DML。对于一张大表来说，执行一次看似安全的类型扩宽，可能意味着业务需要经历几个小时甚至更长时间的写入阻塞。

上一篇文章已经给出了结论：INT 列转为 BIGINT 完全可以不长时间阻塞 DML，并且 AliSQL 已经实现了对应的 Online DDL。不过，实现 Online 只是这个问题的起点。把 Copy DDL 改成 Inplace DDL 之后，如何正确地转换全量数据和 DDL 期间产生的增量数据？Inplace DDL 仍然需要重建整张表，能不能使用多核并行完成？即使并行重建已经足够快，能不能像 Instant ADD COLUMN 一样，完全不读取和重写已有数据？

本文将沿着这三个问题，介绍 AliSQL 中 INT 列转 BIGINT 从 Online、并行到 Instant 的实现过程。和前两篇文章一样，本文所讨论的“不锁表”是指 DDL 的主要执行阶段允许并发 DML，并不代表整个 DDL 生命周期完全不需要 MDL X 锁。Inplace 和 Instant DDL 在开始和结束阶段仍然需要短暂持有 MDL X 锁，这一点在上一篇文章中已经做过详细介绍，本文不再重复。

## 从 Copy 到 Inplace

### 社区版本为什么只能使用 Copy

MySQL Server 层和 InnoDB 层使用了两套不同的类型系统。Server 层使用 Field 描述列，能够区分 MYSQL_TYPE_TINY、MYSQL_TYPE_SHORT、MYSQL_TYPE_LONG、MYSQL_TYPE_LONGLONG 等 SQL 类型；InnoDB 层则将这些整数统一描述成 DATA_INT，再通过 len 和 prtype 区分长度以及 signed/unsigned 属性。

当 Server 层处理 ALTER TABLE 时，会调用 Field::is_equal 判断新老列定义是否兼容，再由 fill_alter_inplace_info 将判断结果转换成 Handler 接口能够识别的 flags。对于社区版本来说，INT 和 BIGINT 是两个不同的 SQL 类型，存储长度也分别是 4 字节和 8 字节，所以 Field::is_equal 会认为两者不兼容。Server 层随后设置 ALTER_STORED_COLUMN_TYPE，InnoDB 在 check_if_supported_inplace_alter 中发现自己不支持这种操作，最终只能退回到 Copy DDL。

社区版本的处理过程如下：

!/monthly/pic/202608/yiyun_images/01-community-copy.png

这里其实存在一个信息差。Server 层知道 INT 和 BIGINT 是不同的类型，但是没有进一步区分“安全的类型扩宽”和“可能丢失数据的类型转换”；InnoDB 层虽然将两者都视为 DATA_INT，但是并不知道 Server 层是否已经确认转换安全。为了保证通用性，社区版本只能将所有列类型转换留在 Server 层，通过 Copy DDL 完成。

因此，要让 INT 转 BIGINT 支持 Inplace DDL，不能简单地让 InnoDB 忽略 ALTER_STORED_COLUMN_TYPE。这样做虽然能够进入 Inplace 流程，但扫描老表和应用增量日志时仍然会把 4 字节的 INT 当成 8 字节的 BIGINT，得到错误的数据。完整的实现至少需要解决两个问题：

  
- Server 层需要识别哪些类型转换属于安全升级，并将它们交给 InnoDB；
  
- InnoDB 需要在全量数据重建和增量日志应用阶段完成真正的数据格式转换。

### 将类型转换识别为安全升级

AliSQL 在 Field::is_equal 的返回值中增加了 IS_EQUAL_UPGRADE，用来表示新老列定义并不相同，但是这个变化属于安全的单向升级。对于整数类型，Field_num::is_upgrade 会按照类型的取值范围进行判断，例如：

  
- TINYINT 可以升级为 SMALLINT、MEDIUMINT、INT 或 BIGINT；
  
- SMALLINT 可以升级为 MEDIUMINT、INT 或 BIGINT；
  
- MEDIUMINT 可以升级为 INT 或 BIGINT；
  
- INT 可以升级为 BIGINT；
  
- BIGINT 已经是 MySQL 中最大的整数类型，不能继续升级。

类型范围只是第一个条件。新老列的 signed/unsigned 属性必须保持一致，AUTO_INCREMENT 属性也不能在这个过程中发生变化。INT UNSIGNED 转 BIGINT UNSIGNED 是安全升级，但是 INT 转 BIGINT UNSIGNED 并不是简单的长度扩展，不能进入这个逻辑。反方向的 BIGINT 转 INT 可能发生溢出，自然也不属于安全升级。

在 Online 转换这条路径中，Server 层识别出 IS_EQUAL_UPGRADE 后，不再将其作为普通的 ALTER_STORED_COLUMN_TYPE 交给 InnoDB，而是将其标记为 RECREATE_TABLE，转换成一次需要重建表的 Inplace DDL。这个过程和 OPTIMIZE TABLE 很相似：创建新的 InnoDB 表和 IBD 文件，扫描老表并构建全部索引，最后用新表替换老表。两者最重要的区别是，INT 转 BIGINT 在重建过程中还需要修改记录格式。

主要代码路径可以简化为：

```
|--> fill_alter_inplace_info
|    |--> Field_long::is_equal
|    |    |--> Field_num::is_upgrade
|    |    |--> return IS_EQUAL_UPGRADE
|    |
|    |--> RECREATE_TABLE
|    |
|    |--> ha_innobase::check_if_supported_inplace_alter
|    |    |--> INNOBASE_ALTER_REBUILD

```
