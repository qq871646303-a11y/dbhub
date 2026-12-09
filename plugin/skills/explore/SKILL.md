---
name: explore
description: 通过 DBHub 工具以省 token 的方式探索数据库 schema；在对你尚未见过的 schema 编写 SQL 之前使用。
---

# DBHub Schema 探索

使用 `search_objects` 的渐进式披露能力 —— 始终从粗到细：

1. **定位：** `object_type: "table"`、`detail_level: "names"`（pattern 默认为 `%`，匹配全部）。即使 schema 很大，开销也很低。
2. **收窄：** 对重要的表使用 `detail_level: "summary"`（行数/列数、注释），用类似 `%order%` 的模式，而不是列出所有内容。
3. **深入：** 只对真正要查询的表使用 `detail_level: "full"`（完整的列、类型、键）—— 绝不要把它作为面对陌生 schema 的第一次、无模式的调用。

用 `object_type: "column"` 配合 `%email%` 之类的模式搜索，是找出哪些表承载某个概念的最快方式。

## 查询

- 抽样数据时始终加 `LIMIT`（SQL Server 用 `TOP`，Oracle 用 `FETCH FIRST n ROWS ONLY`）—— 从 `LIMIT 10` 开始。要描述数据特征，优先用聚合（`COUNT`、`GROUP BY`），而不是拉取原始行。
- 编写 JOIN 前先查看表的 `full` 详情，使用真实的列名 —— 不要猜测后重试。
- 本插件是只读的；如果写入被拒绝，告知用户，而不是试图绕过。
