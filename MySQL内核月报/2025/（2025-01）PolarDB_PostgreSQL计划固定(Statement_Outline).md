# （2025/01）PolarDB PostgreSQL计划固定(Statement Outline)

## PolarDB PostgreSQL计划固定(Statement Outline)

Author: 胡雅竣(雅隽)

前言

在实际运行的数据库环境中，慢 SQL 问题经常困扰着运维团队和开发人员。慢 SQL 的原因多种多样，可能由数据分布不均、统计信息不准确等因素导致。

为了生成更优的执行计划，使用 Hint 来干预优化器行为是一种常见且有效的手段。

然而，直接让数据库管理员在业务 SQL 语句中加上 Hint 会面临诸多挑战：

  
- 中间件生成的 SQL：许多应用的 SQL 是通过中间件自动生成的，手动添加 Hint 并不实际且繁琐。
  
- 发布流程的复杂性：客户需要在应用程序中手动加 Hint，并且每次调整 Hint 都需要发布新的应用版本，这不仅费时费力，还可能带来额外的风险。
  
- HINT 管理的复杂性：在应用程序中加了较多 HINT 后增加了管理成本，数据库管理员难以搞清楚整个系统有多少 HINT。

针对上述困境，PolarDB-PostgreSQL (简称PolarDB-PG) 提供对某类 SQL 自动增加 Hint 的能力。我们将这种功能称为执行计划固定（Statement OUTLINE），简称为 OUTLINE。OUTLINE 允许数据库管理员对特定的 SQL 语句手动固定其执行计划，添加和修改这类 SQL 的 Hint。OUTLINE 提供了以下优势：

  
- 独立于应用程序：无需修改应用程序代码，也不需要重新发布，只需在数据库层面配置即可生效。
  
- 快速响应和调整：能够及时响应和调整执行计划，有效解决慢 SQL 问题，提高系统的稳定性和性能。
  
- 精细化控制和管理：为不同的 SQL 提供不同的 OUTLINE，可以清晰地看到整个系统的 OUTLINE 以及 OUTLINE 的状态（例如命中情况、是否开启等）。

通过 OUTLINE 功能，数据库管理员可以在不影响业务应用程序的前提下，精细控制 SQL 执行计划，高效解决慢 SQL 问题。

针对PostgreSQL设计的OUTLINE

在 PostgreSQL 中，设计和实现简单好用的OUTLINE并不容易，具体来说，会遇到如下问题：

## 如何标识一类SQL

在 PostgreSQL 中，有精心设计的PlanCache模块，合理使用PlanCache会使得SQL免去解析和生成计划，是TP业务性能的核心组件。
为了更好的利用PlanCache，在使用PostgreSQL中需要配合使用Prepare Statement，将变化的参数标识出来，下面是一段使用PostgreSQL JDBC Prepare Statement的例子

```
PreparedStatement ps = con.prepareStatement("SELECT userid,orderid FROM sales WHERE userid = ?");
ps.setInt(1, 666);
ps.execute();
ResultSet rs = ps.getResultSet();
... // handle rs to get result

```
