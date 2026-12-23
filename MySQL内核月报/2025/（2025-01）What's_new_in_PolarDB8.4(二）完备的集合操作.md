# （2025/01）What's new in PolarDB8.4(二）完备的集合操作

## What's new in PolarDB8.4(二）完备的集合操作

Author: 陈江（恬泰）,淇泉

前言

PolarDB8.4已经在内测阶段了，前文介绍了[What’s new in PolarDB8.4(一) prepare once](https://zhuanlan.zhihu.com/p/15536908008) ,本文继续介绍一下PolarDB8.4另一新特性-完备的集合操作，包含union, intersect, except, unary。相比较之下PolarDB8.0.2仅支持union，unary，并且8.4已经能支持集合的任意嵌套操作，大大丰富了实际使用场景。本篇文章将介绍PolarDB8.4集合运算新特性，以及具体是如何实现的。
PolarDB8.4对标的是社区mysql8.4，展示的代码是8.4.2版本代码。先让我们看看8.4里面新增的集合算子

集合操作语法介绍

```
mysql> select * from t1;
+------+
| a    |
+------+
|    1 |
|    2 |
|    2 |
+------+
mysql> select * from t3;
+------+
| a    |
+------+
|    2 |
|    3 |
|    3 |
|    2 |

```
