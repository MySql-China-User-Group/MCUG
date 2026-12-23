# （2025/05）MySQL 无锁哈希表 LF_HASH

## MySQL 无锁哈希表 LF_HASH

Author: 谢榕彪(归墨)

本篇文章主要用代码代码结合一些图来看。

实现一个 无锁哈希表，一共需要考虑实现以下几点：

  
- 无锁动态数组
  
- 线程间如何管理内存，避免释放
  
- 无锁链表

下面我们先一一介绍 MySQL 是如何实现的，最后介绍无锁哈希表实现。

## 1 无锁动态数组 LF_DYNARRAY

LF_DYNARRAY 总共 分为 4 层，每层能容纳的元素是指数级别增加的，如第 0 层能存储 255 个元素，每个 n + 1 层包含 255 个 n 层顶长数组。这样来支持不同纬度的内存扩展。最长支持 4311810304 个元素。LF_HASH 几乎所有涉及数组部分都是基于 LF_DYNARRAY。

```
typedef struct {
  std::atomic<void *> level[LF_DYNARRAY_LEVELS];  // 每个 level 的数组其实地址
  uint size_of_element;  // 数组 element 占据的内存大小
} LF_DYNARRAY;
void lf_dynarray_init(LF_DYNARRAY *array, uint element_size);

```
