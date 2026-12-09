# CLAUDE.md

本文件为 Claude Code（claude.ai/code）在本仓库中处理代码时提供指导。

# DBHub 开发指南

DBHub 是一个零依赖、省 token 的数据库 MCP 服务器，实现了 Model Context Protocol（MCP）服务器接口。这个轻量服务器把兼容 MCP 的客户端（Claude Desktop、Claude Code、Cursor）与各种数据库系统连接起来。

## 命令

- 构建：`pnpm run build` —— 使用 tsup 将 TypeScript 编译为 JavaScript
- 启动：`pnpm run start` —— 运行编译后的服务器
- 开发：`pnpm run dev` —— 同时运行后端（tsx、HTTP 传输、不编译）与 workbench 前端；`pnpm run dev:backend` 只运行服务器并接受参数（`pnpm run dev:backend --config=./dbhub.toml`）
- 类型检查：`pnpm run typecheck` —— 对 `src/`（含测试）执行 `tsc --noEmit`（CI 会运行；Vitest 和 tsx 不检查类型）
- 测试：`pnpm test` —— 运行全部测试
- 监视测试：`pnpm test:watch` —— 以 watch 模式运行测试
- 集成测试：`pnpm test:integration` —— 运行数据库集成测试（需要 Docker）
- 构建冒烟测试：`pnpm test:build` —— 在 `pnpm run build` 之后，逐个 import `dist/` 中的连接器 chunk，以捕获被打进 ESM 的 CJS 驱动（`scripts/smoke-test-build.mjs`；新增连接器时要加入它的文件匹配模式）
- Claude Code 插件：`plugin/` 将 DBHub 打包为 Claude Code 插件 —— `.mcp.json` 启动 `npx @bytebase/dbhub`（版本固定为插件版本），使用随包提供的只读 `plugin/dbhub.toml`（DSN 通过 `plugin/.claude-plugin/plugin.json` 的 `userConfig` 提示输入，并以 `DBHUB_DSN` 传入），另外还有 `/dbhub:setup` 和 `/dbhub:explore` 两个技能。用 `claude plugin validate ./plugin` 校验；用 `claude --plugin-dir ./plugin` 测试。
- Codex 插件：同一个 `plugin/` 目录也服务于 Codex —— `plugin/.codex-plugin/plugin.json` 是清单文件，指向 `plugin/mcp.codex.json`（而不是 `.mcp.json`，因为 Codex 不会展开其中的 `${CLAUDE_PLUGIN_ROOT}` / `${user_config.*}` 占位符）。Codex 没有安装时提示，因此服务器从 Codex 启动时的环境（`env_vars`）转发 `DBHUB_DSN`，并通过 `cwd = "."`（相对于已安装的插件根目录解析）找到 `./dbhub.toml`。技能是共享的，因此要保持与宿主无关。Codex 的 marketplace 是 `.agents/plugins/marketplace.json`（Codex 优先使用它而不是 `.claude-plugin/marketplace.json`）。用一个临时 home 目录测试：`CODEX_HOME=/tmp/codex-home codex plugin marketplace add . && CODEX_HOME=/tmp/codex-home codex plugin add dbhub@dbhub`，然后执行 `codex mcp list`。
- 版本管理：`package.json` 是唯一真源。`pnpm version <bump>` 会提升版本并自动运行 `scripts/sync-version.mjs`，把版本同步到 `plugin/.claude-plugin/plugin.json`、`plugin/.codex-plugin/plugin.json`、`plugin/.mcp.json`、`plugin/mcp.codex.json` 和 `server.json`（这些文件无法在构建时写入版本 —— 插件直接从 git 读取、没有构建步骤；而 `server.json` 自身的版本正是 npm 发布流程（`.github/workflows/npm-publish.yml`）在重新发布前向 MCP Registry 核对的值 —— registry 发布作为同一 workflow 的后续步骤，在 npm 发布成功后执行）。`mcpb/manifest.json` 无需同步 —— `scripts/build-mcpb.mjs` 在构建时从 `package.json` 写入版本。如果其中任何文件与 `package.json` 不一致，或 `plugin/dbhub.toml` 与 `mcpb/dbhub.toml` 出现差异，`src/__tests__/plugin-consistency.test.ts` 会让 CI 失败。
- MCP Bundle：`pnpm run build:mcpb` —— 将 DBHub 打包为 `.mcpb` bundle，供兼容 MCPB 的客户端使用（Claude Desktop、Claude Code、MCP for Windows；参见 `mcpb/` 与 `scripts/build-mcpb.mjs`）；`pnpm run test:mcpb` 通过 stdio 对打包后的 bundle 做冒烟测试。由 `.github/workflows/mcpb-release.yml` 发布到 GitHub releases。该 bundle 按设计为只读（`mcpb/dbhub.toml`），DSN 通过 `mcpb/manifest.json` 中声明的 `DBHUB_DSN` 环境变量提供（TOML `${ENV_VAR}` 插值）。

## 架构概览

代码库采用以 MCP 协议为中心的模块化架构：

```
src/
├── connectors/          # 各数据库的具体实现
│   ├── postgres/        # PostgreSQL 连接器
│   ├── mysql/           # MySQL 连接器
│   ├── mariadb/         # MariaDB 连接器
│   ├── sqlserver/       # SQL Server 连接器
│   ├── oracle/          # Oracle 连接器（node-oracledb Thin 模式，无需 Instant Client）
│   ├── clickhouse/      # ClickHouse 连接器（基于 HTTP 接口的 @clickhouse/client）
│   └── sqlite/          # SQLite 连接器
├── tools/               # MCP 工具处理器
│   ├── execute-sql.ts   # SQL 执行处理器
│   ├── search-objects.ts  # 带渐进式披露的统一搜索/列表
│   ├── explain-sql.ts   # 按需开启的 EXPLAIN 计划工具（从不执行目标语句）
│   └── health-check.ts  # 按需开启的连接池 + 缓冲缓存指标工具（Postgres/MySQL/MariaDB/SQL Server/Oracle/ClickHouse）
├── utils/               # 共享工具
│   ├── dsn-obfuscate.ts # DSN 安全
│   ├── response-formatter.ts # 输出格式化
│   ├── allowed-keywords.ts  # 只读 SQL 分类原语
│   ├── result-columns.ts    # 结果行的唯一列名（重复列 → `_1`、`_2`；连接器按位置读取行）
│   └── sql-access-policy.ts # 语句类别 → 判定结果管线（只读语义的唯一来源）
└── index.ts             # 入口，负责传输处理
```

关键架构模式：
- **连接器注册表**：数据库连接器的动态注册系统
- **连接器管理器**：管理数据库连接（单个或多个）
  - 支持通过 TOML 配置多数据库
  - 用 `Map<id, Connector>` 维护命名连接
  - `getConnector(sourceId?)` 按 ID 返回连接器，未指定时返回默认（第一个）
  - `getCurrentConnector(sourceId?)` 是供工具处理器使用的静态方法
  - 向后兼容单连接模式
  - 位置：`src/connectors/manager.ts`
- **传输抽象**：同时支持 stdio（桌面工具）和 HTTP（网络客户端）
  - HTTP 传输端点：`/mcp`（与官方 MCP SDK 标准对齐）
  - 在 `src/server.ts` 中用 `createMcpHandler`（MCP SDK v2）实现，同一个工厂服务两个协议时代：原生支持无状态的 2026-07-28 修订版，2025 时代客户端则走默认的 `legacy: 'stateless'` 回退（每请求新建服务器，规范标准的 SSE 分帧响应；legacy 路径上的 GET/DELETE 返回 405）
  - stdio 使用 `@modelcontextprotocol/server/stdio` 的 `serveStdio`（按连接固定协议时代）
  - 2026-07-28 客户端会在 `tools/list` 上获得缓存提示（`ServerOptions` 中的 `cacheHints`：5 分钟 TTL、`private` 作用域），并发送 `Mcp-Method`/`Mcp-Name` 头，可用于网关路由/限流
  - 测试位于 `src/__tests__/json-rpc-integration.test.ts`
- **工具处理器**：清晰分离 MCP 协议关注点
  - 每个处理器（内置与自定义）都在 `runToolRequest`（`src/utils/tool-handler-helpers.ts`）内运行：它负责懒连接、构造成功/错误响应包、归类连接失败并记录请求追踪。处理器主体返回自己的数据，对自己诊断出的失败抛出 `ToolError(message, code)`。
  - 一个内置工具由两张以工具名为键的表描述 —— 元数据在 `BUILTIN_TOOL_METADATA`（`src/utils/tool-metadata.ts`，注册与 API 工具列表共用）中，schema 与处理器在 `BUILTIN_TOOL_HANDLERS`（`src/tools/index.ts`）中。新增内置工具意味着两张表各加一项，并在 `src/tools/builtin-tools.ts` 中加入名称；`builtin-tool-table.integration.test.ts` 会校验二者一致。
  - 多数据库路由按工具名而非参数进行：每个 source 注册一个工具实例，命名为 `execute_sql_{source_id}` / `search_objects_{source_id}`（单 source 配置保留裸名 `execute_sql` / `search_objects`）。参见 `src/tools/index.ts` 与 `src/utils/tool-metadata.ts`。`source_id` 只出现在工具的*输出*元数据中。
- **省 token 的 schema 探索**：带渐进式披露的统一搜索/列表工具
  - `search_objects`：一个工具同时支持按模式搜索和列出全部对象
  - pattern 参数默认为 `%`（匹配所有）—— 列表场景可省略
  - 详情级别：`names`（最少）、`summary`（含元数据）、`full`（完整结构）
  - 支持：schema、表、视图、列、存储过程、函数、索引
  - 灵感来自 Anthropic 用于降低 token 消耗的 MCP 代码执行模式
- **集成测试基类**：共享测试工具，保证各连接器测试方式一致

## 配置

DBHub 支持三种配置方式：

### 1. TOML 配置文件（多数据库）
**推荐用于需要多个数据库连接的项目**

- 用 `--config=path/to/config.toml` 加载（参见 `src/config/toml-loader.ts` 中的 `resolveTomlConfigPath`）
- 配置结构：
  - `[[sources]]` —— 数据库连接定义，带唯一的 `id` 字段
  - `[[tools]]` —— 工具配置（执行设置、自定义工具）
- 示例：
  ```toml
  [[sources]]
  id = "prod_pg"
  dsn = "postgres://user:pass@localhost:5432/production"
  connection_timeout = 60
  query_timeout = 30

  [[sources]]
  id = "staging_mysql"
  type = "mysql"
  host = "localhost"
  database = "staging"
  user = "root"
  password = "secret"

  # 工具配置（readonly、max_rows 是工具级设置）
  [[tools]]
  name = "execute_sql"
  source = "prod_pg"
  readonly = true
  max_rows = 1000

  [[tools]]
  name = "search_objects"
  source = "prod_pg"
  ```
- 关键文件：
  - `src/types/config.ts`：TOML 结构的 TypeScript 接口
  - `src/config/toml-loader.ts`：TOML 解析与校验
  - `src/config/__tests__/toml-loader.test.ts`：完整测试套件
- 特性：
  - 按 source 的设置：SSH 隧道、超时、SSL 配置
  - 按工具的设置：`readonly`、`max_rows`（在 `[[tools]]` 段配置，而不是 `[[sources]]`）
  - 自定义工具：定义可复用、带参数的 SQL 操作
  - 文件路径中 `~/` 的展开
  - 日志中自动隐藏密码
  - 第一个 source 是默认数据库
- 在 MCP 工具中的用法：每个 source 拥有自己的工具，后缀为规范化后的 source id（例如 `execute_sql_prod_pg(sql)`、`search_objects_staging_mysql(...)`）
- 完整配置参考见 `dbhub.toml.example`
- 文档：https://dbhub.ai/config/toml

### 2. 环境变量（单数据库）
- 将 `.env.example` 复制为 `.env`，按你的数据库连接进行配置
- 两种配置方式：
  - 将 `DSN` 设为完整连接串（推荐）
  - 设置独立参数：`DB_TYPE`、`DB_HOST`、`DB_PORT`、`DB_USER`、`DB_PASSWORD`、`DB_NAME`
- 通过环境变量配置 SSH 隧道：`SSH_HOST`、`SSH_PORT`、`SSH_USER`、`SSH_PASSWORD`、`SSH_KEY`、`SSH_PASSPHRASE`

### 3. 命令行参数
- `--dsn`：数据库连接串（单数据库；不能与 TOML 配置同时使用）
- `--transport`：`stdio`（默认）或 `http`，后者使用可流式 HTTP 传输（端点：`/mcp`）
- `--port`：HTTP 服务器端口（默认 8080）
- `--host`：HTTP 绑定主机（默认 `0.0.0.0`；环境变量 `DBHUB_HOST`）
- `--allowed-hosts`：HTTP `Host`/`Origin` 头中额外接受的主机名，逗号分隔，用于 DNS 重绑定防护（环境变量 `DBHUB_ALLOWED_HOSTS`）。回环地址始终允许；在通配绑定（`0.0.0.0`/`::`）时，本机主机名和 IP 会自动允许，因此本地/按 IP 访问无需配置。其他名称（例如反向代理/公网 DNS 名）需要设置此参数；使用 `*` 可在你已有认证/代理前置时关闭检查。参见 `src/utils/cross-origin.ts` 中的 `buildAllowedHosts`/`getSelfHosts`。
- `--auth-token`：每个 HTTP 请求都必须通过 `Authorization: Bearer <token>` 提供的 Bearer token，逗号分隔（环境变量 `DBHUB_AUTH_TOKEN`）。默认不设置（无认证）；配置 token 本身就是开启开关 —— 没有单独的强制开关。逗号分隔列表支持零停机轮换（加入新 token、重新部署、移除旧 token）以及为每个客户端分配 token。`/healthz` 豁免。这不是 OAuth —— 而是扁平的共享密钥白名单，不是完整的基于身份的授权；参见 `src/utils/auth-token.ts` 中的 `validateAuthToken`。
- `--config`：TOML 配置文件路径
- `--demo`：使用内置 SQLite 员工数据库
- `--readonly` / `--max-rows`（以及 `READONLY` / `MAX_ROWS` 环境变量）：已移除。使用其中任何一个都会在启动时退出，并提示改用 TOML `[[tools]]` 的 `readonly` / `max_rows` 设置 —— 参见 `src/config/env.ts` 中的 `rejectRemovedEnvVars` / `failRemovedSetting`
- SSH 隧道选项：`--ssh-host`、`--ssh-port`、`--ssh-user`、`--ssh-password`、`--ssh-key`、`--ssh-passphrase`、`--ssh-agent`
- 文档：https://dbhub.ai/config/command-line

### 配置优先级

**数据库来源**来自 TOML 文件（`--config`）或 DSN。TOML 可定义一个或多个数据库的
source；DSN 只能配置一个，因此同时使用 `--config` 和 `--dsn` 会抛错 —— 参见
`src/config/env.ts` 中的 `resolveSourceConfigs`。

该限制刻意只针对 `--dsn` 参数。`DSN` 和 `DB_*` 环境变量（导出的或来自 `.env` 的）
不受限制，因为 TOML 的 `${VAR}` 插值会读取它们：`dsn = "${DSN}"` 是一种受支持的、
把凭据留在文件之外的方式。

未指定 `--config` 时，DSN 按以下顺序解析：
1. `--dsn` 命令行参数
2. `DSN` 环境变量
3. 独立的 `DB_*` 环境变量
4. `.env` 文件（开发环境为 `.env.local`，生产环境为 `.env`）

**所有其他设置**（`--transport`、`--port`、`--host`、`--allowed-hosts` 等）不放在
TOML 中，遵循相同的顺序：
1. 命令行参数
2. 环境变量
3. `.env` 文件
4. 内置默认值

## 数据库连接器

- 在 `src/connectors/{db-type}/index.ts` 中新增连接器
- 实现 `src/connectors/interface.ts` 中的 `Connector` 与 `DSNParser` 接口
- 用 `ConnectorRegistry.register(connector)` 注册连接器
- 共享的连接器代码 —— 应复用而不是为每个连接器重新实现：
  - `src/connectors/mysql-family-connector.ts`：MySQL 和 MariaDB 的基类（introspection、健康检查，以及 `executeStatements`，即拆分 → 行数上限 → 执行 → 逐语句结果集的流程）。只有因驱动而异的部分留在子类中：连接池建立、查询的发起与超时方式，以及超时连接如何丢弃。同级的 `mysql-family-*.ts` 文件存放共享的目录查询、健康检查和 `sslmode` 处理。
  - `src/connectors/sqlserver/request-helpers.ts`：参数绑定、只读逃逸检查、`collectInfoMessages`，以及 `runRolledBack` —— 每条 SQL Server 只读路径（execute 与 `EXPLAIN ANALYZE`）都经过的、始终回滚的事务。
  - `src/connectors/introspection-utils.ts`：`groupIndexColumns`，用于一行一列列出索引的目录。
  - `src/utils/home-dir.ts`：`expandHomeDir`，所有路径选项统一的 `~/` 展开（SQLite 数据库路径在 `sqlite-dsn.ts` 中有自己的规则）。
  - `src/utils/safe-url.ts`：`SafeURL`，以及 `rawQueryParamValues`，用于处理空值必须被拒绝（而不是视为未设置）的参数（如 `sslmode`）。
- ClickHouse（`src/connectors/clickhouse/index.ts`）是无状态的：每条语句一个 HTTP 请求，`readonly = 1`、`query_timeout`（`max_execution_time`）和 `[sources.session]` 作为设置随每个请求发送。`max_rows` 通过读取流式响应施加，而不是由 `sql-row-limiter.ts` 处理。其余内容见连接器内的注释（只读用户级别、流中途抛出的错误、精确数字、客户端侧截止时间）。
- DSN 示例：
  - PostgreSQL：`postgres://user:password@localhost:5432/dbname?sslmode=disable`
  - MySQL：`mysql://user:password@localhost:3306/dbname?sslmode=disable`
  - MariaDB：`mariadb://user:password@localhost:3306/dbname?sslmode=disable`
  - SQL Server：`sqlserver://user:password@localhost:1433/dbname?sslmode=disable`
  - SQL Server（命名实例）：`sqlserver://user:password@localhost:1433/dbname?instanceName=ENV1`
  - SQL Server（NTLM）：`sqlserver://user:password@localhost:1433/dbname?authentication=ntlm&domain=MYDOMAIN`
  - Oracle：`oracle://user:password@localhost:1521/FREEPDB1`（路径是服务名；SID 用 `?sid=ORCL`；`sslmode=require`/`verify-full` 切换到 TCPS）
  - ClickHouse：`clickhouse://user:password@localhost:8123/dbname`（HTTP 接口；`sslmode=require`/`verify-full` 切换到 HTTPS 并默认端口 8443，与 ClickHouse Cloud 一致）
  - SQLite：`sqlite:///path/to/database.db`（绝对路径）、`sqlite:///./database.db`（相对路径：相对于工作目录，在 TOML 中设置时相对于配置文件）或 `sqlite:///:memory:` —— 所有形式及其解析都在 `src/utils/sqlite-dsn.ts` 中
- SSL 模式：`sslmode=disable`（不使用 SSL）、`sslmode=require`（使用 SSL 但不验证证书）、`sslmode=verify-ca`（PostgreSQL、MySQL 和 MariaDB，验证 CA）、`sslmode=verify-full`（所有网络数据库，验证 CA + 主机名）。MySQL/MariaDB 的校验和各驱动的映射位于 `src/connectors/mysql-family-ssl.ts` 及各连接器的 `*SslOptions`；未知值会被拒绝。在 PostgreSQL 上，验证模式用 `sslrootcert` 指定 CA 证书路径。PostgreSQL 客户端证书认证：在 DSN 或 TOML source 中使用 `sslcert` + `sslkey`（PEM、未加密、两者必需；`sslmode` 必须为 `require`、`verify-ca` 或 `verify-full` —— `disable` 或未设置会被拒绝）。

## 测试方式

关于运行和排查测试的详细指导，请参阅[测试技能](.claude/skills/testing/SKILL.md)。在处理测试、测试失败或 Docker/数据库容器问题时，该技能会自动激活。

要点：
- 针对单个组件和工具的单元测试
- 使用 Testcontainers 对真实数据库进行集成测试
- 所有连接器都有全面的集成测试覆盖
- 测试特定数据库：`pnpm test src/connectors/__tests__/{db-type}.integration.test.ts`
- SSH 隧道测试：`pnpm test postgres-ssh.integration.test.ts`

## SSH 隧道支持

DBHub 支持通过堡垒机建立 SSH 隧道，以安全连接数据库：

- 通过命令行选项配置：`--ssh-host`、`--ssh-port`、`--ssh-user`、`--ssh-password`、`--ssh-key`、`--ssh-passphrase`、`--ssh-agent`
- 通过环境变量配置：`SSH_HOST`、`SSH_PORT`、`SSH_USER`、`SSH_PASSWORD`、`SSH_KEY`、`SSH_PASSPHRASE`、`SSH_AUTH_SOCK`
- 支持 SSH 配置文件：使用主机别名时自动读取 `~/.ssh/config`
- 实现在 `src/utils/ssh-tunnel.ts`，使用 `ssh2` 库
- SSH 配置解析在 `src/utils/ssh-config-parser.ts`，使用 `ssh-config` 库
- 检测到 SSH 配置时自动建立隧道
- 支持密码、密钥和 SSH agent 认证（agent 可通过 `--ssh-agent`、TOML 的 `ssh_agent` 或 `SSH_AUTH_SOCK` 提供，在任何显式密码/密钥之后提供给每一跳；使 `ssh_password`/`ssh_key` 变为可选）
- 从 `~/.ssh/config` 拾取到的、ssh2 无法解析的密钥（例如已加密且无口令）在有密码或 agent 可用时会被跳过（`SSHTunnelConfig` 中的 `privateKeyDiscovered`）；显式配置的密钥永远不会被跳过
- 默认 SSH 密钥检测（尝试 `~/.ssh/id_rsa`、`~/.ssh/id_ed25519` 等）
- 隧道生命周期由 `ConnectorManager` 管理

## 代码风格

- 启用 strict 模式的 TypeScript
- ES modules，import 中带 `.js` 扩展名
- 导入分组：Node.js 核心模块 → 第三方 → 本地模块
- 变量/函数用 camelCase，类/类型用 PascalCase
- 为函数参数/返回值添加显式类型注解
- 数据库连接使用 try/finally（始终释放客户端）
- 优先使用 async/await，而不是回调和 Promise 链
- 统一错误消息格式
- 数据库操作使用参数化查询
- 用 zod schema 校验输入
- 为环境变量提供回退值
- 使用有描述性的变量/函数名
- 保持函数职责单一、聚焦
