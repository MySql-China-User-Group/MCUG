# （2025/06）DuckLake初探

## DuckLake初探

Author: 田镜祺（缘祺）

DuckDB在2025年5月的新版本中发布了新的插件：DuckLake，该插件可以理解为是一种完全基于SQL数据库的Lakehouse系统的实现。在本文中，将首先说明该插件的使用场景，然后通过对DuckLake的简单使用来说明其基本原理。

[DuckLake: SQL as a Lakehouse Format](https://duckdb.org/2025/05/27/ducklake.html)

## Lakehouse

在论文《Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics》中对LakeHouse系统这样定义：基于低成本并且可直接访问的存储构建的数据管理系统，能提供传统分析型DBMS的管理和性能特性，如ACID事务，数据版本控制，审计，索引，缓存和查询优化。

!/monthly/pic/202506/yuanqi_pic/lakehouse.png

简单来说，所谓的低成本并可直接访问的存储一般就指对象存储服务上保存的Parquet或者ORC等open direct-access data formats文件。LakeHouse系统直接操作和管理对象存储服务上的文件，并且能够针对这些文件提供ACID事务，版本控制，查询优化等一系列传统分析型DBMS能够提供的能力。

对比LakeHouse系统和传统分析型数据库，最主要的差别就是在数据的组织方式上，传统分析型数据库的所有文件由自己管理，自己定义文件格式，好处的方便管理，坏处是其它系统想要使用数据必须使用ETL将数据整合到数据仓库中。而LakeHouse管理Parquet或者ORC等open format的文件，open format文件允许数据能够在多个系统中方便的读取和分析，但这些文件原生不支持ACID事务，版本控制，查询优化等高级功能，因此必须在其之上构建LakeHouse系统进行数据管理。

在DuckLake中，metadata layer是一个核心组件，它用来保存元数据，例如哪些文件是哪些表的哪个版本的一部分，基于这个layer，就可以实现ACID事务，版本控制等功能。而DuckLake相较于其他LakeHouse系统的主要区别其实就是metadata的管理方式不同，其他LakeHouse系统通过读写json，manifest等文件进行元数据记录，而DuckLake使用SQL修改表的方式来进行元数据管理。

## DuckLake

DuckLake是LakeHouse的系统的一种基于SQL数据库的实现，它能够用来管理Parquet文件。DuckLake的架构也就非常直观：就是一些Parquet文件 + 一个SQL数据库。

需要注意的是，得益于DuckDB对于MySQL，PGSQL等插件的支持，DuckLake中具体使用哪种SQL数据库可以由用户自行决定，唯一的要求是该数据库必须支持ACID操作和主键，并具备标准的SQL支持。在本文中，为了简便，直接使用DuckDB作为元数据管理的数据库。

### 初始化

在DuckLake中，所有metadata信息都是以表的形式存在的，因此对DuckLake系统初始化其实就是创建一系列表。
启动DuckDB客户端，执行以下语句：

```
ATTACH 'ducklake:metadata.ducklake' AS my_ducklake (DATA_PATH '/root/data');

```
