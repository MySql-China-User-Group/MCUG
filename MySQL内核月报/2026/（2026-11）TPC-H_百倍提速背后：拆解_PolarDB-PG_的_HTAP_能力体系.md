# （2026/11）TPC-H 百倍提速背后：拆解 PolarDB-PG 的 HTAP 能力体系

## TPC-H 百倍提速背后：拆解 PolarDB-PG 的 HTAP 能力体系

Author: 杨泽(勉仁)

亿级数据的分析，能否直接在业务库内完成？本文沿列存引擎 → 行列混查 → 复杂查询优化 → 超级物化视图四条主线，拆解阿里云 PolarDB PostgreSQL 版（以下简称 PolarDB-PG）的库内 HTAP 能力。

## 1 背景：库内分析的三重挑战

从离线数仓到实时同步，再到库内分析，企业始终面对三重挑战：分析性能、数据实时性与架构复杂度。原生行存直接分析，亿级聚合往往耗时较长；ETL 到数仓，又引入同步延迟、多套系统与运维成本。

!/monthly/pic/202611/mianren_images/fig-1-challenges.png

图 1 库内分析的三重挑战：分析性能、数据实时性与架构简洁往往难以兼得

PolarDB-PG 的差异不只是增加一个列存引擎，而是以列存索引和列存表为基础，打通存储、路由、优化与预计算：既支持业务库内的原地分析，也可作为汇聚库或加工后数据的分析服务平台，以行列混查兼顾极致的速度与性价比。

!/monthly/pic/202611/mianren_images/fig-2-architecture.png

图 2 沿一条分析 SQL 的生命周期，补齐四个动作：存、路由、计划、预计算，四者可自由叠加

## 2 列存引擎：让数据适合分析

  
行存服务事务，列存服务分析：存量表原地提速百倍，分析性能不输数仓。

能力建设

PolarDB-PG 以 DuckDB 为向量化执行内核，提供两种形态：

  
- 列存索引（IMCI）：行存表的列式副本，行列自动同步，建索引即可开启分析加速。

```
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_csi ON orders USING CSI;

```
