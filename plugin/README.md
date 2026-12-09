# 适用于 Claude Code 和 Codex 的 DBHub 插件

[DBHub](https://dbhub.ai) 的插件 —— 一个极简、省 token 的数据库 MCP 服务器，支持 PostgreSQL、MySQL、MariaDB、SQL Server、Oracle、ClickHouse 和 SQLite。同一个目录服务两个宿主：Claude Code 读取 `.claude-plugin/plugin.json` + `.mcp.json`，Codex 读取 `.codex-plugin/plugin.json` + `mcp.codex.json`。完整指南：https://dbhub.ai/claude-code-plugin 与 https://dbhub.ai/codex-plugin

## 包含内容

- **MCP 服务器**：注册 `dbhub`（通过 `npx @bytebase/dbhub`，版本固定为本插件的版本），暴露两个工具：`execute_sql` 和 `search_objects`。
- **`dbhub:setup`**：帮助构造连接串、排查连接失败，并在需要时升级为多数据库 TOML 配置的技能。
- **`dbhub:explore`**：教会 agent 省 token 的渐进式披露工作流，用于探索 schema（`names` → `summary` → `full`）。

## 安装

### Claude Code

在 Claude Code 中（本仓库通过 `.claude-plugin/marketplace.json` 同时充当插件市场）：

```
/plugin marketplace add bytebase/dbhub
/plugin install dbhub@dbhub
```

如果要在插件本身上开发，可以从代码检出目录加载：`claude --plugin-dir ./plugin`。

Claude Code 会在安装时提示输入数据库连接串（DSN），并保存到安全存储中，例如 `postgres://user:password@localhost:5432/dbname` —— 运行 `/dbhub:setup` 可获得构造帮助。之后要修改，打开 `/plugin` → dbhub → configuration。

### Codex

本仓库同时是 Codex 市场（`.agents/plugins/marketplace.json`）：

```bash
codex plugin marketplace add bytebase/dbhub
codex plugin add dbhub@dbhub
```

Codex 没有安装时提示，因此插件从启动 Codex 的环境的 `DBHUB_DSN` 环境变量读取 DSN —— 例如在 shell 配置中 `export DBHUB_DSN="postgres://user:password@localhost:5432/dbname"`。开发时，可把代码检出目录添加为本地市场：`codex plugin marketplace add /path/to/dbhub`。

## 设计上只读

与 [MCPB bundle](https://dbhub.ai/mcpb) 一样，本插件附带固定的只读配置（`dbhub.toml`）：变更类语句会被 SQL 分类器拒绝，数据库会话在引擎级设为只读，结果上限为 1000 行。请搭配最小权限的只读数据库账号使用。

需要写入权限、多数据库、SSH 隧道或自定义工具？改用你自己的 [TOML 配置](https://dbhub.ai/config/toml)直接注册 DBHub：

```bash
# Claude Code
claude mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --config /path/to/dbhub.toml

# Codex
codex mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --config /path/to/dbhub.toml
```

## 要求

- Node.js >= 22.5.0（`npx` 会在首次启动时获取 `@bytebase/dbhub` 包）
