> [!NOTE]  
> 如果你需要企业级数据库 MCP 服务器，并希望内置审批流、访问控制、数据脱敏和审计日志等 DBHub 之外的护栏能力，请了解 [Bytebase](https://www.bytebase.com/)。

<p align="center">
<a href="https://code.claude.com/docs/en/mcp#example-query-your-postgresql-database"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/featured-by-claude-code-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="docs/images/featured-by-claude-code-light.svg" /><img alt="入选 Claude Code 官方文档 — 阅读 DBHub 示例" src="docs/images/featured-by-claude-code-light.svg" width="280" height="64" /></picture></a>
</p>

<p align="center">
<a href="https://dbhub.ai/" target="_blank">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bytebase/dbhub/main/docs/images/logo/full-dark.svg" width="75%">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bytebase/dbhub/main/docs/images/logo/full-light.svg" width="75%">
  <img src="https://raw.githubusercontent.com/bytebase/dbhub/main/docs/images/logo/full-light.svg" width="75%" alt="DBHub Logo">
</picture>
</a>
</p>

<p align="center">
<a href="https://glama.ai/mcp/servers/bytebase/dbhub"><img src="https://glama.ai/mcp/servers/bytebase/dbhub/badges/score.svg" alt="Glama 上的 bytebase/dbhub MCP 服务器" /></a>
</p>

```bash
            +------------------+    +--------------+    +------------------+
            |                  |    |              |    |                  |
            |  Claude Desktop  +--->+              +--->+    PostgreSQL    |
            |                  |    |              |    |                  |
            |  Claude Code     +--->+              +--->+    SQL Server    |
            |                  |    |              |    |                  |
            |  Codex           +--->+    DBHub     +--->+    Oracle        |
            |                  |    |              |    |                  |
            |  Cursor          +--->+              +--->+    SQLite        |
            |                  |    |              |    |                  |
            |  VS Code         +--->+              +--->+    MySQL         |
            |                  |    |              |    |                  |
            |  Copilot CLI     +--->+              +--->+    MariaDB       |
            |                  |    |              |    |                  |
            |                  |    |              +--->+    ClickHouse    |
            |                  |    |              |    |                  |
            +------------------+    +--------------+    +------------------+
                 MCP Clients           MCP Server             Databases
```

DBHub 是一个极简的 MCP 服务器：省 token、零依赖，默认只提供两个工具，其余工具按需开启。这个轻量网关让兼容 MCP 的客户端连接并探索各种数据库：

- **极简**：零依赖、省 token，用最少的 MCP 工具最大化上下文窗口
- **多数据库**：通过单一接口支持 PostgreSQL、MySQL、MariaDB、SQL Server、Oracle、ClickHouse 和 SQLite
- **多连接**：通过 TOML 配置同时连接多个数据库
- **护栏**：只读模式、行数限制和查询超时，防止失控操作
- **安全访问**：SSH 隧道与 SSL/TLS 加密

<p align="center">
 <img src="docs/images/community-logo-wall.png" alt="我们的社区包含来自 30 家公司和 10 所高校的开发者，包括 Microsoft、NVIDIA、Amazon、Google、Oxford、Cornell、Duke、Tsinghua、Peking、KAIST、UBC 和 Waseda。" width="100%" />
</p>

## Token 效率

DBHub 的两个内置工具定义使用 `cl100k_base` 分词器合计 **261 个 token**。

| MCP 服务器 | 定义 Token 数 | 工具数 |
|------------|-------------------|-------|
| **DBHub 2.0.1** | **261** | 2 |
| MCP Toolbox 1.18.0 | 3,901 | 29 |
| Supabase MCP 0.19.0 | 6,982 | 36 |

统计的是完整工具定义，而非会话用量。配置与复现步骤见 [2026 年 11 月基准测试](https://dbhub.ai/blog/database-mcp-server-token-benchmark-2026)。

## 使用场景

- **本地开发**：用 Claude Code、VS Code、Cursor 等工具进行 schema 探索、查询校验和数据调试
- **非技术人员访问**：通过 Claude Desktop、VS Code、Cursor 等向非技术同事暴露经过筛选的只读视图
- **多数据库整合**：用一个 DBHub 进程替代为每个数据库单独运行的 MCP 服务器
- **生产排障**：带护栏的只读诊断，防止查询失控

> 只读模式是护栏，不是权限边界。请始终使用最小权限的只读数据库用户连接。参见[只读模式](https://dbhub.ai/config/read-only-mode)。

## 支持的数据库

PostgreSQL、MySQL、SQL Server、MariaDB、Oracle、ClickHouse 和 SQLite。

## MCP 工具

DBHub 实现了以下用于数据库操作的 MCP 工具：

- **[execute_sql](https://dbhub.ai/tools/execute-sql)**：执行 SQL 查询，支持事务与安全控制
- **[search_objects](https://dbhub.ai/tools/search-objects)**：通过渐进式披露搜索和探索数据库 schema、表、列、索引与存储过程
- **[explain_sql](https://dbhub.ai/tools/explain-sql)**（按需开启）：不执行语句，只展示查询的执行计划
- **[health_check](https://dbhub.ai/tools/health-check)**（按需开启）：报告连接池状态与缓冲缓存命中率
- **[自定义工具](https://dbhub.ai/tools/custom-tools)**：在 `dbhub.toml` 配置文件中定义可复用、带参数的 SQL 操作

## Workbench

DBHub 内置一个[Web 界面](https://dbhub.ai/workbench/overview)，用于与数据库工具交互。它提供了可视化方式，无需 MCP 客户端即可执行查询、运行自定义工具并查看请求追踪。

<table>
  <tr>
    <td colspan="2">
      <strong>Workbench 概览</strong><br /><br />
      <a href="docs/images/workbench/workbench.webp"><img src="docs/images/workbench/workbench.webp" alt="DBHub Workbench 展示连接详情与可用工具" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>执行 SQL</strong><br /><br />
      <a href="docs/images/workbench/execute-sql.webp"><img src="docs/images/workbench/execute-sql.webp" alt="SQL 编辑器展示员工查询及其结果" width="100%" /></a>
    </td>
    <td width="50%" valign="top">
      <strong>请求追踪</strong><br /><br />
      <a href="docs/images/workbench/request-trace.webp"><img src="docs/images/workbench/request-trace.webp" alt="最近的 SQL 请求，含执行时间与客户端信息" width="100%" /></a>
    </td>
  </tr>
</table>

## 安装

```bash
npx @bytebase/dbhub@latest --transport http --port 8080 --dsn "postgres://user:password@localhost:5432/dbname?sslmode=disable"
```

在 Claude Code 中，安装[插件](https://dbhub.ai/claude-code-plugin)：

```
/plugin marketplace add bytebase/dbhub
/plugin install dbhub@dbhub
```

在 Codex 中，安装[插件](https://dbhub.ai/codex-plugin)（从 `DBHUB_DSN` 读取连接串）：

```bash
codex plugin marketplace add bytebase/dbhub
codex plugin add dbhub@dbhub
```

也可以通过以下方式使用：

- [Docker 镜像](https://dbhub.ai/installation#docker)
- [MCP Bundle](https://dbhub.ai/mcpb)（一键安装，只读）

全部安装方式见[安装指南](https://dbhub.ai/installation)，参数说明见[命令行选项](https://dbhub.ai/config/command-line)，同时连接多个数据库见[多数据库配置](https://dbhub.ai/config/toml)。

## 替换 `@modelcontextprotocol/server-postgres`

参考实现 PostgreSQL MCP 服务器 `@modelcontextprotocol/server-postgres` 已归档，并在 npm 上标记为弃用（"Archived and unmaintained; no security guarantees"）。DBHub 是仍在维护的替代品。只需更换包名并通过 `--dsn` 传入连接串；现有的 `postgresql://` URL 可直接使用。

替换前：

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

替换后：

```json
{
  "mcpServers": {
    "dbhub": {
      "command": "npx",
      "args": ["-y", "@bytebase/dbhub@latest", "--dsn", "postgresql://localhost/mydb"]
    }
  }
}
```

旧服务器只执行只读查询。仅使用 `--dsn` 时，DBHub 的 `execute_sql` 也允许写入。若要保持只读，请将 `--config` 指向设置了 `readonly = true` 的 TOML 文件。[替换指南](https://dbhub.ai/blog/modelcontextprotocol-server-postgres-alternative)给出了该配置及其他差异。

## 开发

需要 Node.js >= 22.5.0（DBHub 使用内置的 `node:sqlite` 模块）。

```bash
# 安装依赖
pnpm install

# 以开发模式运行
pnpm dev

# 构建并运行生产版本
pnpm build && pnpm start --transport stdio --dsn "postgres://user:password@localhost:5432/dbname"
```

参见[测试](.claude/skills/testing/SKILL.md)与[调试](https://dbhub.ai/config/debug)。

品牌指南（logo 资源、Zinc 配色主题与资源同步流程）见 [BRANDING.md](BRANDING.md)。

## 贡献者

<a href="https://github.com/bytebase/dbhub/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=bytebase/dbhub" />
</a>

## Star 历史

<a href="https://www.star-history.com/?repos=bytebase%2Fdbhub&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=bytebase/dbhub&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=bytebase/dbhub&type=date&legend=top-left" />
   <img alt="Star 历史图表" src="https://api.star-history.com/chart?repos=bytebase/dbhub&type=date&legend=top-left" />
 </picture>
</a>
