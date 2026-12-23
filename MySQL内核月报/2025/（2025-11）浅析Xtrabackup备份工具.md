# （2025/11）浅析Xtrabackup备份工具

## 浅析Xtrabackup备份工具

Author: 昭晨

## 引言

在MySQL数据库运维过程中，为保证业务的完整性，经常需要对数据库进行备份。虽然mysqldump是最常用的逻辑备份工具，但在面对TB级大表或需要不停机备份的场景时，其存在较明显的性能瓶颈。

针对这种备份场景，一种更高效的解决方案是使用热备份工具，即Percona XtraBackup，对MySQL数据库的全量备份和增量备份。

本文将带你全面了解 XtraBackup的常用命令和典型使用场景，并从代码层面简述其工作原理。

## 什么是XtraBackup

XtraBackup是Percona提供的一款开源免费的MySQL热备份工具，用于MySQL数据库的备份场景。其主要有以下优点：

  
- 支持数据库的全量备份和增量备份。
  
- 支持对InnoDB等直接进行热备份，通过直接复制数据页的方式进行物理级备份。
  
- 备份期间MySQL数据库服务持续可用，不需要对数据表加锁，对数据库业务影响小。
  
- 支持在备份时对数据进行压缩和加密，并可以通过xbstream流式备份的方式，将备份后的数据通过网络工具传输到远程。

Xtrabackup常用于日常的全量/增量备份，主从复制的初始化，数据库迁移与克隆以及灾难恢复等场景。

如无特别说明，本文基于MySQL之后的版本进行论述。需要注意的是，xtrabackup的版本和MySQL的版本有较强的对应关系。对于更早的MySQL版本（如5.6, 5.7等版本），需要使用xtrabackup 2.4版本。在8.0及之后的MySQL版本中，xtrabackup的版本应大于等于MySQL的版本，且尽量保持一致。

## 主要流程和原理

以一主一备的两个实例，并且希望通过全量备份主库的数据来搭建备库的使用场景为例，主要的流程是backup + prepare + copy-back / move-back。本文中涉及的代码为Percona XtraBackup 8.0.22-15版本的代码。

#### backup

这一过程主要是将主库中的各类数据备份到用户指定的路径中。

#### 常用命令

这一过程的命令和常用的参数如下：

  
xtrabackup –defaults-file=[your cnf file] –backup -u[user] -S[socket] -H[host] -P[port] -p[password] –target-dir=[your backup dir] –stream=xbstream

这些参数的含义如下：

  
- --defaults-file：数据库启动时使用的cnf文件，和需要备份的数据库一致
  
- --backup：指定本次操作是xtrabackup中的backup操作
  
- --target-dir：备份文件存放的位置，一般需要指定该参数，不指定时则默认为./xtrabackup_backupfiles/
  
- --stream=xbstream：可选参数，表示是否使用xbsteam流式备份。如果使用了该参数，可以结合网络工具在发送端发送backup的数据，并在接收端接收和解压backup的数据。流式备份常用于跨机备份的场景中。

如果使用了xbstream流式备份工具，参考命令如下：

接收端的命令如下，其中port表示nc工具监听的端口，-x表示xbstream使用解压操作，-C指定解压后的文件存放的位置，等同于指定target-dir。

```
nc -l4 [port] 2>> [xbstream.log] | xbstream -x -C [target-dir]  2>> [xbstream.log]

```
