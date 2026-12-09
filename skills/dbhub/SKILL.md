---
name: dbhub
description: 通过 DBHub MCP 服务器查询数据库的指南。只要需要探索数据库 schema、查看表结构，或通过 DBHub 的 MCP 工具（search_objects、execute_sql，以及按需开启的 explain_sql 和 health_check）运行 SQL 查询，就使用本技能。适用于任何数据库查询、schema 探索、数据获取或通过 MCP 执行 SQL 的任务 —— 即使用户只是说"看看数据库"或"帮我找点数据"。本技能确保你遵循正确的"先探索"工作流，而不是猜测表结构。
---

# DBHub 数据库查询指南

通过 DBHub 的 MCP 服务器操作数据库时，始终遵循 **先探索、后查询** 的模式。不理解 schema 就直接写 SQL 是最常见的错误 —— 它会导致查询失败、浪费 token，并让用户沮丧。

## 可用工具

DBHub 默认提供两个 MCP 工具，另有按需开启的工具：

| 工具 | 用途 |
|------|---------|
| `search_objects` | 探索数据库结构 —— schema、表、列、索引、存储过程、函数 |
| `execute_sql` | 对数据库执行 SQL 语句 |
| `explain_sql`（按需开启） | 不执行语句，只展示查询的执行计划 —— 仅当该 source 的配置启用时才存在 |
| `health_check`（按需开启） | 报告连接池状态与缓冲缓存命中率 —— 仅当该 source 的配置启用时才存在；除 SQLite 外所有数据库都支持。在 ClickHouse 上，`buffer_cache` 是 mark cache，空闲 HTTP 连接不计入 |

如果配置了多个数据库，DBHub 会为每个 source 注册独立的工具（例如 `search_objects_prod_pg`、`execute_sql_staging_mysql`）。调用对应名称的工具即可选择目标数据库。

如果 `explain_sql` 可用（检查工具列表），优先用它判断查询是否高效，而不是猜测 —— 它始终可以安全调用，即使面对允许写入或只读的 source，因为它从不执行语句。

如果 `health_check` 可用，且查询看起来很慢或连接似乎耗尽，先调用它再推测 —— 它报告实时的连接池和缓存命中数据，而不是让你猜原因。

## "先探索、后查询"工作流

每个数据库任务都应遵循以下递进步骤。关键思路是每一步都收窄关注范围，这样你永远不会浪费 token 加载不需要的信息。

### 第 1 步：了解有哪些 schema

```
search_objects(object_type="schema", detail_level="names")
```

这能让你掌握整体布局。大多数数据库都有一个主 schema（例如 PostgreSQL 的 `public`、SQL Server 的 `dbo`），以及可以忽略的系统 schema。

### 第 2 步：找到相关表

了解 schema 后，列出其中的表：

```
search_objects(object_type="table", schema="public", detail_level="names")
```

如果要找特定的表，使用模式匹配：

```
search_objects(object_type="table", schema="public", pattern="%user%", detail_level="names")
```

`pattern` 参数使用 SQL LIKE 语法：`%` 匹配任意字符，`_` 匹配单个字符。

如果需要更多上下文来判断正确的表（行数、列数、表注释），改用 `detail_level="summary"`。

### 第 3 步：检查表结构

写任何查询之前，先理解列：

```
search_objects(object_type="column", schema="public", table="users", detail_level="full")
```

这会返回列名、数据类型、可空性和默认值 —— 编写正确 SQL 所需的一切。

要理解查询性能或连接模式，还应检查索引：

```
search_objects(object_type="index", schema="public", table="users", detail_level="full")
```

### 第 4 步：编写并执行查询

现在你已经知道确切的表和列名，可以编写精确的 SQL：

```
execute_sql(sql="SELECT id, email, created_at FROM public.users WHERE created_at > '2024-01-01' ORDER BY created_at DESC")
```

## 渐进式披露：选择合适的详情级别

`detail_level` 参数控制 `search_objects` 返回多少信息。从最少信息开始，只在需要的地方深入 —— 这能让响应快速且省 token。

| 级别 | 得到什么 | 何时使用 |
|-------|-------------|-------------|
| `names` | 仅对象名称 | 浏览、寻找正确的表 |
| `summary` | 名称 + 元数据（行数、列数、注释） | 在相似的表之间做选择、了解数据量 |
| `full` | 完整结构（带类型的列、索引、存储过程定义） | 编写查询前、理解表关系 |

**经验法则：** 广泛探索用 `names`，收窄范围用 `summary`，只对将要查询的具体表用 `full`。

## 处理多个数据库

当 DBHub 配置了多个数据库 source 时，它会为每个 source 注册独立的工具实例。工具名遵循 `{tool}_{source_id}` 模式：

```
# 查询生产环境 PostgreSQL 数据库
search_objects_prod_pg(object_type="table", schema="public", detail_level="names")
execute_sql_prod_pg(sql="SELECT count(*) FROM orders")

# 查询预发环境 MySQL 数据库
search_objects_staging_mysql(object_type="table", detail_level="names")
execute_sql_staging_mysql(sql="SELECT count(*) FROM orders")
```

单数据库配置下，工具就是不带后缀的 `search_objects` 和 `execute_sql`。当用户提到特定数据库或环境时，调用对应名称的工具。

## 搜索特定对象

`search_objects` 工具支持跨所有对象类型的有针对性搜索：

```
# 查找名称中包含 "order" 的所有表
search_objects(object_type="table", pattern="%order%", detail_level="names")

# 跨所有表查找名为 "email" 的列
search_objects(object_type="column", pattern="email", detail_level="names")

# 查找匹配某模式的存储过程
search_objects(object_type="procedure", schema="public", pattern="%report%", detail_level="summary")

# 查找函数
search_objects(object_type="function", schema="public", detail_level="names")
```

## 常见模式

### "我们有哪些数据？"
1. 列出 schema → 用 `summary` 级别列出表 → 选出相关表 → 用 `full` 级别检查

### "从数据库里取 X"
1. 搜索与 X 相关的表 → 检查列 → 编写有针对性的 SELECT

### "这些表之间是什么关系？"
1. 用 `full` 级别检查两张表（列 + 索引能揭示外键和连接列）

### "执行这条具体的 SQL"
如果用户提供了确切的 SQL，可以直接执行。但如果它因列或表错误而失败，应退回探索工作流，而不是猜测修复方法。

## 错误恢复

查询失败时：
- **未知表/列**：用 `search_objects` 找到正确的名称，而不是猜测各种变体
- **Schema 错误**：先列出可用的 schema —— 表可能位于与预期不同的 schema 中
- **权限错误**：数据库可能处于只读模式；检查是否只允许 SELECT 语句
- **多条语句**：`execute_sql` 支持用 `;` 分隔的多条 SQL 语句

## 不要做的事

- **不要猜测表名或列名。** 始终先用 `search_objects` 验证。错误的猜测会浪费一次往返，并让对话变得混乱。
- **不要一上来就倾倒整个 schema。** 使用渐进式披露 —— 从 `names` 开始，只对真正要查询的表深入到 `full`。
- **不要在多数据库环境中用错工具。** 如果用户提到特定数据库，调用对应 source 的工具变体（例如 `execute_sql_prod_pg`），而不是通用的 `execute_sql`。
- **不要盲目重试失败的查询。** 如果 SQL 失败，先调查 schema 理解原因，再重试。
