# （2025/10）庖丁解InnoDB之Lock

## 庖丁解InnoDB之Lock

Author: 王康

隔离性（Isolation）是关系型数据库非常重要的特性。顾名思义，隔离性是要对并发运行在数据库上的事务做隔离，其本质是在数据库并发性能和事务正确性之间做权衡，为此数据库通常会提供不同程度的隔离级别供用户选择。而并发控制，就是保证不同隔离级别正确性的内部实现机制。Lock是现代数据库，尤其是单机数据库中最常见的并发控制手段，InnoDB采用的就是基于Lock的并发控制。本文将介绍InnoDB所支持的隔离级别，增删改查的过程中是如何完成加锁的，以及InnoDB的Lock自身的实现细节（代码相关主要基于[MySQL 8.0[1]](https://github.com/mysql/mysql-server/tree/8.0)）。

隔离级别及并发控制

数据库隔离性的保证其实是在提供给用户一种选择， 愿意牺牲多少单个事务的独立性来换取更高的数据库并发性能。那么，统一且清晰的隔离级别设置，对于用户使用和预期数据库的行为就变得非常重要。1992年ANSI首先尝试指定统一的隔离级别标准，其定义了不同级别的异象(phenomenas)， 包括：脏读（Dirty Read），读到了其他事务还未提交的数据；不可重复读（Non-Repeatable/Fuzzy Read），由于其他事务的修改或删除，对某数据的两次读取结果不同；以及幻读（Phantom Read），由于其他事务的修改，增加或删除，导致Range的结果失效（如where 条件查询）。并通过能排除多少这些异象来定义了，不做限制的Read Uncommitted，排除了脏读的Read Committed。排除了脏读和不可重复读的Repeatable Read，以及排除了所有这三种异象的Serializable四种隔离级别，当然这个标准中存在一些问题和歧义，这里不展开讨论，更多的可以参考[数据库事务隔离发展历史[2]](https://catkang.github.io/2018/08/31/isolation-level.html)。

数据库为了实现上述隔离级别的保证，就需要对事务的操作做冲突检测，对有冲突的事务延迟或丢弃，这就是数据库的并发控制机制。一方面，根据对冲突的乐观程度，可以分为，在操作甚至是事务开始之前就检测冲突的基于Lock的方式；在操作真正写数据的时候检测的基于Timestamp的方式；以及在事务Commit时才检测的基于Validation的方式三种。另一方面，根据是否采用多版本来避免读写之间的互相阻塞，分为单版本和多版本，也就是MVCC。关于这方面更多的讨论可以参考[浅析数据库并发控制机制[3]](https://catkang.github.io/2018/09/19/concurrency-control.html)。

基于Lock的方式降低了冲突发生后回滚的代价，并且更符合数据库使用者的直观感觉，因此成为大多数数据库，尤其是单机数据库的选择。InnoDB采用的就是Lock + MVCC的实现方式，具体来说：对与写事务，会在修改记录之前对这一行记录加锁并持有，以此来避免冲突的发生；而对于只读事务，会默认采用MVCC的的方式，这种方式不需要加锁，而是在事务第一次读操作（RR）或者当前语句开始（RC）时，获取并持有一个当时实例全局的事务活跃状态，作为自己的ReadView，相当于对当时的事务状态打了一个Snapshot，后续访问某一行的时候，会根据这一行上面记录的事务ID，通过自己持有的ReadView来判断是否可见，如果不可见，再沿着记录上的Roll Ptr去Undo中查找自己可见的历史版本。这种读的方式我们也称之为快照读（Snapshot Read）。与之对应的，InnoDB还支持加锁读（Lock Read）的方式，当Select语句中使用了如Select....for Update/Share时，这时查询不再通过MVCC的方式，而是像写操作一样，先对需要访问的记录加锁，之后再读取记录内容，这种方式会跟写请求相互阻塞， 从而读到的也一定是该记录当前最新的值，因此也被称为当前读。

!http://catkang.github.io/assets/img/innodb_lock/lock_read.png

上图展示的是写操作、加锁读以及快照读对数据不同的访问模式，可以看出，写操作和加锁读访问的是记录的当前最新版本，而快照读访问的是一个历史时刻的数据版本，因此在同一个事务中混用两种模式，可能会遇到有些反直觉的现象，比如官方文档中给出的一个[例子[4]](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)：

```
SELECT COUNT(c1) FROM t1 WHERE c1 = 'xyz';
-- Returns 0: no rows match.
DELETE FROM t1 WHERE c1 = 'xyz';
-- Deletes several rows recently committed by other transaction.

```
