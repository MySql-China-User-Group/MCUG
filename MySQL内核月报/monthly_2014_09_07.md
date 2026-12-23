# （2014/09）MariaDB · 性能优化 · Extended Keys

##  MariaDB · 性能优化 · Extended Keys 

Author: 

MariaDB 10.0.8增加了一种新的执行计划——Extended Keys。

它充分利用了InnoDB的隐藏列来做执行计划，因为我们都知道InnoDB的索引组织表会把主键放在最末尾，所以实际上每个索引最后都包含了主键。

打开和关闭这个优化器选项的命令如下：

Enable:
    
    
    set optimizer_switch=&#039;extended_keys=on&#039;;
    

Disable:
    
    
    set optimizer_switch=&#039;extended_keys=off&#039;;
    

MariaDB 10.0.8中默认选项是 'extended_keys=off'. MariaDB 10.0.9开始默认选项是 'extended_keys=on'.

看一个例子：

有一个DBT-3/TPC-H 测试中用到的SQL如下
    
    
    select o_orderkey
    from part, lineitem, orders
    where p_retailprice &gt; 2095 and o_orderdate=&#039;1992-07-01&#039;
    and o_orderkey=l_orderkey and p_partkey=l_partkey;
    

这个查询是寻找发生在1992-07-01 并且零售价格高于2095的orderkeys.

通过 Extended Keys, 这个查询可以通过下面的计划执行:

扫描i_p_retailprice索引获得p_retailprice>2095的行，再从 extended keys中读取p_partkey（主键）的值。 对于每一个p_partkey的值，通过对lineitem表的i_l_partkey索引扫描，从 extended index中获取l_orderkey（主键）。 对于每一个被选中的l_orderkey值，再通过i_o_orderdate索引去查找o_orderkey（主键）的值。 这种访问方式所有的访问数据都没有回表，所以性能好的多。

下面是执行计划:
    
    
    MariaDB [dbt3sf10]&gt; explain
    -&gt; select o_orderkey
    -&gt;   from part, lineitem, orders
    -&gt;   where p_retailprice &gt; 2095 and o_orderdate=&#039;1992-07-01&#039;
    -&gt;         and o_orderkey=l_orderkey and p_partkey=l_partkey\G
    *************************** 1\. row ***************************
    id: 1
    select_type: SIMPLE
    table: part
    type: range
    possible_keys: PRIMARY,i_p_retailprice
    key: i_p_retailprice
    key_len: 9
    ref: NULL
    rows: 100
    Extra: Using where; Using index
    *************************** 2\. row ***************************
    id: 1
    select_type: SIMPLE
    table: lineitem
    type: ref
    possible_keys: PRIMARY,i_l_suppkey_partkey,i_l_partkey,i_l_orderkey,i_l_orderkey_quantity
    key: i_l_partkey
    key_len: 5
    ref: dbt3sf10.part.p_partkey
    rows: 15
    Extra: Using index
    *************************** 3\. row ***************************
    id: 1
    select_type: SIMPLE
    table: orders
    type: ref
    possible_keys: PRIMARY,i_o_orderdate
    key: i_o_orderdate
    key_len: 8
    ref: const,dbt3sf10.lineitem.l_orderkey
    rows: 1
    Extra: Using index
    3 rows in set (0.00 sec)
    

  
阅读： \-  [![知识共享许可协议](https://i.creativecommons.org/l/by-nc-sa/3.0/88x31.png)](http://creativecommons.org/licenses/by-nc-sa/3.0/)  
本作品采用[知识共享署名-非商业性使用-相同方式共享 3.0 未本地化版本许可协议](http://creativecommons.org/licenses/by-nc-sa/3.0/)进行许可。 
