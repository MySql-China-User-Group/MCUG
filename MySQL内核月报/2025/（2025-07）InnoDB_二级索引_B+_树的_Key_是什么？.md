# （2025/07）InnoDB 二级索引 B+ 树的 Key 是什么？

## InnoDB 二级索引 B+ 树的 Key 是什么？

Author: 王炳杰（唤舟）

## 导言

MySQL InnoDB 采用索引组织表存储数据，对于聚簇索引，Key 是主键字段，Value 是行数据。对于二级索引，普遍认知是它包含了二级索引字段和主键字段，但这里存在一个细节问题，二级索引 B+ 树的 Key 是什么？该问题可以从这两个角度展开思考：

  
- 聚簇索引是 unique 的，但二级索引并不一定是，非 unique 的二级索引如何实现？
  
- InnoDB 使用 MVCC 来避免读写冲突：当一个更新操作只改变了主键的值（pkv，primary key value）而未改变二级索引字段值（skv，secondary key value）的时候，聚簇索引上表现为删除 + 插入，此时二级索引该如何维护呢？update in place 是不合理的

实际上，InnoDB 二级索引的 Key 是二级索引字段 + 不在其中的主键字段，这样能简单直接地解决上述问题。接下来通过源码一探究竟

## 二级索引的结构

已有两篇内核月报文章有相关的分析：

  
- MySQL · 引擎特性 · 二级索引分析
  
- MySQL · 源码阅读 · 创建二级索引

本文主要拓展两点：

  
- 索引结构是怎么定义的？（index_def_t and dict_index_t）
  
- 二级索引中间节点和叶子节点的 record 是什么样的？（包括 bulk load 和 insert 路径）

### 结构

!/monthly/pic/202507/2025-07-25-huanzhou-media/bb8a89e7747f24490177d259fc0edd43a2a56e0a.png

这里对文 1 中的一张图进行了补充：

  
- innobase_create_index_def -> index_def_t（该结构文 1 中进行了描述）
  
- dict_index_build_internal_non_clust -> dict_index_t

```
struct dict_index_t {
  ...
    unsigned n_uniq : 10;     /*!< number of fields from the beginning
                                which are enough to determine an index
                                entry uniquely */
    unsigned n_def : 10;      /*!< number of fields defined so far */
    unsigned n_fields : 10;   /*!< number of fields in the index */
    unsigned n_nullable : 10; /*!< number of nullable fields */
    dict_field_t *fields; /*!< array of field descriptions */ 
    // 和 n_def 是一一对应的，和 tuple 里的 fields 也是一一对应的
  ...
}

```
