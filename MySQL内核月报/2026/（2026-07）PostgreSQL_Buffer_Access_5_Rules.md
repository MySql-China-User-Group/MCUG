# （2026/07）PostgreSQL Buffer Access 5 Rules

## PostgreSQL Buffer Access 5 Rules

Author: baotiao

src/backend/storage/buffer/README 是 PG 社区维护 buffer manager 的官方设计文档. 它在开头列了 5 条 buffer access rules, 提 patch / review 时直接引用. 这 5 条规则合起来定义了 PG 的 Pin 协议, 也是 PG 和 InnoDB buffer manager 设计上真正分叉的地方.

#### 同步原语先看清楚

PG 的 buffer 上有两个独立的同步原语:

  
- Pin — atomic refcount, 防止 slot 被 evict 换成别的 page. 持有时间可长可短, 甚至跨函数 / 跨节点传递都行.
  
- Content Lock — LWLock, share / exclusive 两种模式, 保护 page 字节内容的并发访问. 持有时间应当尽量短.

PG 的关键设计选择是: 这两个原语可以脱钩. 拿到一个 buffer 之后, pin 和 content lock 是分别 acquire / release 的, 中间可以出现 “只持 pin 不持 content lock” 这种状态, 而且这种状态在 OLTP 主流路径里到处都是.

后面 5 条规则全是在 “pin / content lock 怎么组合使用” 这个空间里画出几条边界.

#### Rule 1: 访问 tuple 的基本条件

  
To scan a page for tuples, one must hold a pin and either shared or exclusive content lock.

要访问一个 page 上的 tuple, 必须同时持有 pin + content lock (share 或 exclusive 都行). 这是基线, 后面 4 条规则都是在这个基线上做加减.

#### Rule 2: Pin 保证 tuple 物理位置稳定

  
Once one has determined that a tuple is interesting (visible to the current transaction) one may drop the content lock, yet continue to access the tuple’s data for as long as one holds the buffer pin. Therefore the tuple cannot go away while the pin is held (see rule #5). Its state could change, but that is assumed not to matter after the initial determination of visibility is made.

这条是 Pin 协议里最有意思的一条. 它明确允许这种状态 — 只持 Pin, 不持 Content Lock.

在这个状态下, tuple 的物理位置 (line pointer + tuple bytes 在 page 内的偏移) 保证不变. 所以上层代码可以拿着 HeapTuple 这样的 in-buffer 裸指针跨函数 / 跨执行节点传递, 只要 Pin 还在就一直有效.

这个保证不是 Pin 自己提供的, 是 Pin 通过 Rule 5 间接提供的. Pin 本身只阻挡 slot 被换 page, 阻挡不了 page 内的物理整理. 但是物理整理 (HOT prune / vacuum / PageRepairFragmentation) 需要 cleanup lock, 而 cleanup lock 要求 refcount = 1, 所以只要我还持 Pin, 没人能进来搬 tuple.

“Its state could change, but that is assumed not to matter after the initial determination of visibility is made” 的意思是:

  
- Visibility check 在持 content lock 期间已经做完, 决策已经定. 后续即使 hint bit / xmin / xmax 被并发改, reader 不会回头重做 visibility check.
  
- Tuple 的 data payload 不会变, 因为 PG 是 immutable tuple — UPDATE 不是原地改, 是删一个 + 插一个新的. Reader 通过 t_data 后续访问 payload 拿到的值跟做 visibility check 那一刻的是同一个 tuple 实体.
  
- 物理位置不变, 由 Pin 通过 Rule 5 保证.

三件事合起来才让 “释放 content lock 之后继续用 t_data 访问 tuple” 是安全的.

带来的副作用: page 级的 cleanup lock 竞争

backend 在只持 Pin、不持 content lock 的状态下继续引用 buffer 里的 tuple 时, vacuum 在同一个 page 上拿不到 cleanup lock (Rule 5 要 refcount = 1). 这个影响是 page 级的, 只影响当前被 pin 的那个 page 的物理整理 (prune / freeze / defrag).

Non-aggressive vacuum 拿不到 cleanup lock 时降级走 lazy_scan_noprune, 跳过这个 page 的 prune / freeze, 不等待:

  
A non-aggressive vacuum may choose to skip pruning and freezing if it cannot acquire a cleanup lock on the buffer right away. In this case, it may miss cleaning up dead tuples and their associated index entries (though it is free to reap any existing dead items on the page).

只有需要推进 freeze horizon 的 aggressive vacuum 才必须等 cleanup lock — 它不能跳过待 freeze 的 page (跳了 relfrozenxid 就推进不了).

长事务对 vacuum 的整表影响 (整表 dead tuple 收不掉, bloat 涨) 走的是另一条路径: 老事务的 backend_xmin 卡住 MVCC horizon, dead tuple 在 vacuum 眼里还不算 dead. 这跟 buffer pin 是两件独立的事, 不要混在一起.

#### Rule 3: 修改 header 多字段必须持 exclusive content lock

  
To add a tuple or change the xmin/xmax fields of an existing tuple, one must hold a pin and an exclusive content lock on the containing buffer. This ensures that no one else might see a partially-updated state of the tuple while they are doing visibility checks.

Rule 3 解决的不是 “指针已经传给上层” 的问题 (那是 Rule 2). Rule 3 解决的是 visibility check 的多字段一致性.

为什么是多字段问题

PG 的 visibility check (HeapTupleSatisfiesVisibility 系列) 是一个读多个字段然后组合判断的过程, 典型路径要读:

  
- t_xmin (32 bit)
  
- t_xmax (32 bit)
  
- t_infomask (flag 集合)
  
- t_infomask2
  
- t_ctid (跟 HOT chain 时)

判断逻辑是 “xmin 提交了吗? xmax 提交了吗? 在我的 snapshot 范围内吗? 是 lock-only 的 xmax 还是真删除? 是 HOT update 吗?” — 这些字段必须作为一个整体保持一致, 否则会得出错误的可见性结论.

具体场景

T1 在做 HOT update, 要修改老 tuple X 的几个字段:

```
写入 1: t_xmax    = T1.xid           /* 标记 X 被 T1 删 */
写入 2: t_infomask 加 HEAP_HOT_UPDATED + 调整 lock 信息
写入 3: t_ctid    = new_tid          /* 指向 HOT 链下一版本 */

```
