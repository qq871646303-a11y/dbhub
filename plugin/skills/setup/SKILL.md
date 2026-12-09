---
name: setup
description: 将 DBHub 连接到数据库，或修复连接失败；也涵盖修改 DSN、写入权限或多数据库配置。
---

# DBHub 安装配置

本插件以只读方式运行 DBHub，并将结果限制为 1000 行。数据库连接串（DSN）的存放位置取决于你所在的宿主：

- **Claude Code：** 在插件的配置对话框中输入，保存在 Claude Code 的安全存储中。
- **Codex：** 从启动 Codex 的环境的 `DBHUB_DSN` 环境变量读取。

## 连接或修改数据库

1. **如果用户还没有 DSN，帮他们构造一个：**
   - PostgreSQL：`postgres://user:password@localhost:5432/dbname`
   - MySQL：`mysql://user:password@localhost:3306/dbname`
   - MariaDB：`mariadb://user:password@localhost:3306/dbname`
   - SQL Server：`sqlserver://user:password@localhost:1433/dbname`
   - Oracle：`oracle://user:password@localhost:1521/FREEPDB1`（路径是服务名）
   - ClickHouse：`clickhouse://user:password@localhost:8123/dbname`（HTTP 端口；ClickHouse Cloud 用 `?sslmode=require` 并改用 `8443`）
   - SQLite：`sqlite:///absolute/path/to/database.db`（无需凭据）

   需要 SSL 时追加 `?sslmode=require`（本地数据库用 `sslmode=disable`）。密码中的特殊字符要做 URL 编码。建议使用最小权限的只读数据库账号。完整的 DSN 选项（SQL Server 命名实例/NTLM、PostgreSQL 证书验证）：https://dbhub.ai/installation

2. **让用户自己设置** —— 他们不应把密码粘贴到聊天中：
   - **Claude Code：** 运行 `/plugin`，打开 **dbhub** → 配置，在那里设置连接串。
   - **Codex：** 在 shell 配置（例如 `~/.zshrc`）中加入 `export DBHUB_DSN='<dsn>'`，然后从新的 shell 启动 Codex，以便继承该变量。

3. **重新连接：**
   - **Claude Code：** 运行 `/mcp` 并重连 `dbhub` 服务器（或重启 Claude Code）。
   - **Codex：** 重启 Codex，然后用 `/mcp` 检查 `dbhub` 服务器。

## 排查连接失败

- 服务器启动时退出并报 `references unset environment variable(s): DBHUB_DSN`，说明 DSN 没有送达它。在 Codex 中，这意味着启动 Codex 的环境没有设置 `DBHUB_DSN`（桌面应用可能不会继承你的 shell 配置 —— 如果是这样，请按最后一节直接注册 DBHub）。
- 在插件之外测试 DSN（在聊天中展示任何内容时都要隐藏密码）：
  ```bash
  echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"setup-check","version":"0"}}}' | DBHUB_DSN='<dsn>' npx -y @bytebase/dbhub@latest --transport stdio --config <plugin-root>/dbhub.toml
  ```
  返回 JSON `initialize` 响应说明配置已解析、服务器已启动；连接错误则指向主机/端口/凭据/SSL 问题。
- 常见原因：本机无法访问数据库（主机/端口、VPN、防火墙）、`sslmode` 错误、密码中的特殊字符未编码、SQLite 路径不是绝对路径。
- 如果服务器瞬间退出并报 `sh: dbhub: command not found`，或 npm 报告 `~/.npm/_npx/` 下缺少 `package.json`，说明 npx 缓存条目已损坏（并发或中断的 npx 运行可能留下安装到一半的状态）。找到并删除 `~/.npm/_npx/*/` 下 `@bytebase/dbhub` 的条目，然后重新连接 —— npx 会重新干净地安装。
- 首次启动会下载包，可能需要一分钟；如果服务器超时一次，重新连接即可。
- 需要 Node.js >= 22.5.0（`node --version`）。

## 当本插件不够用时

本插件只覆盖一个数据库，且为只读。若需要写入权限、多数据库、SSH 隧道或自定义工具，请用自己的 TOML 配置直接注册 DBHub：

```bash
# Claude Code
claude mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --config /path/to/dbhub.toml

# Codex
codex mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --config /path/to/dbhub.toml
```

主动提出帮用户编写该 TOML —— 格式参考：[TOML 配置](https://dbhub.ai/config/toml)。建议之后禁用本插件，以避免两个重叠的 DBHub 实例。
