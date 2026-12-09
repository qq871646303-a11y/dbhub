---
name: testing
description: 运行并排查 DBHub 的测试，包括单元测试、基于 Testcontainers 的集成测试以及各数据库专用测试。当被要求运行测试、修复测试失败、调试集成测试、排查 Docker/数据库容器问题或新增测试时使用。验证代码改动是否正确、或需要调查 CI 测试失败时也使用。
---

# 测试技能

本技能帮助你在 DBHub 项目中运行、编写和排查测试。

## 测试命令

```bash
pnpm test              # 运行全部测试（单元 + 集成）
pnpm test:unit         # 仅单元测试（不需要 Docker）
pnpm test:watch        # 交互式 watch 模式
pnpm test:integration  # 仅集成测试（需要 Docker）
pnpm test:build        # 在 `pnpm run build` 之后：import dist/ 中的每个连接器 chunk
pnpm test:mcpb         # 在 `pnpm run build:mcpb` 之后：通过 stdio 对打包后的 bundle 做冒烟测试
```

运行特定测试文件：
```bash
pnpm test src/connectors/__tests__/postgres.integration.test.ts
pnpm test src/utils/__tests__/allowed-keywords.test.ts
```

运行名称匹配某模式的测试：
```bash
pnpm test -- --testNamePattern="PostgreSQL"
```

调试时输出详细信息：
```bash
pnpm test:integration --reporter=verbose
```

## 测试架构

Vitest 在 `vitest.config.ts` 中配置了两个 project：
- **unit**：所有 `*.test.ts` 文件，但排除文件名中含 `*integration*` 的
- **integration**：仅 `*integration*.test.ts` 文件

这意味着命名约定很重要 —— 集成测试的文件名中**必须**包含 `integration`，才能被正确归类。

### 测试文件位置

**单元测试**（`*.test.ts` 且名称中不含 `integration`；不需要 Docker）：
- `src/utils/__tests__/` —— 工具函数测试（SQL 解析与分类、访问策略、行数限制、DSN 脱敏、SafeURL、SQLite DSN、SSH 配置与隧道、标识符引用、参数映射、结果列、查询超时、配置监视器、认证 token、跨域、AWS RDS 签名器……）
- `src/tools/__tests__/` —— 工具处理器测试（execute-sql、search-objects、explain-sql、health-check、custom-tool-handler、registry、builtin-tools）
- `src/config/__tests__/` —— 配置测试（环境变量解析、TOML 加载）
- `src/connectors/__tests__/` —— 连接器单元测试（dsn-parser、manager、oracle、clickhouse（针对模拟 HTTP 服务器）、各连接器的超时/认证/连接池行为、只读事务策略）
- `src/requests/__tests__/` —— 请求存储测试
- `src/__tests__/` —— 连接器加载与 `plugin-consistency.test.ts`（插件/bundle/注册表清单与 `package.json` 保持一致）

**集成测试**（文件名中含 `integration`）。用 `git ls-files 'src/**/*integration*.test.ts'` 列出它们。

需要 Docker（Testcontainers）：
- `src/connectors/__tests__/postgres.integration.test.ts`
- `src/connectors/__tests__/postgres-ssh.integration.test.ts`
- `src/connectors/__tests__/postgres-client-cert.integration.test.ts`
- `src/connectors/__tests__/mysql.integration.test.ts`
- `src/connectors/__tests__/mariadb.integration.test.ts`
- `src/connectors/__tests__/sqlserver.integration.test.ts`
- `src/connectors/__tests__/oracle.integration.test.ts`
- `src/connectors/__tests__/clickhouse.integration.test.ts`

无需 Docker 即可运行（内存 SQLite 或不涉及数据库）：
- `src/connectors/__tests__/sqlite.integration.test.ts`
- `src/connectors/__tests__/multi-sqlite-sources.integration.test.ts`
- `src/__tests__/json-rpc-integration.test.ts`
- `src/__tests__/http-bind-host.integration.test.ts`
- `src/api/__tests__/sources.integration.test.ts`
- `src/api/__tests__/requests.integration.test.ts`
- `src/config/__tests__/ssh-config-integration.test.ts`
- `src/utils/__tests__/tool-metadata.integration.test.ts`
- `src/tools/__tests__/builtin-tool-table.integration.test.ts`

### IntegrationTestBase

数据库连接器集成测试继承 `src/connectors/__tests__/shared/integration-test-base.ts` 中的 `IntegrationTestBase<TContainer>`。这个抽象类提供：

- **生命周期**：`registerLifecycle()` 注册 `beforeAll`（启动容器，120 秒超时 → 连接 → 准备测试数据）和 `afterAll`（清理）钩子
- **共享测试套件**：`createCommonTests()` 运行 `createConnectionTests()`、`createSchemaTests()`、`createTableTests()`、`createSQLExecutionTests()`、`createStoredProcedureTests()`、`createCommentTests()`、`createErrorHandlingTests()`、`createMaxRowsTests()` 和 `createReadonlyBackstopTests()` 的全部内容；`createSSLTests()` 对容器能报告会话加密的引擎按需开启（`expectSessionEncryption` 钩子）
- **方言钩子**：`DatabaseTestConfig` 的标志位控制某个引擎无法运行的测试；当行数限制不是 `LIMIT` 时（SQL Server 的 `TOP`、Oracle 的 `FETCH FIRST`），覆盖 `userLimitedSQL(n)`
- **`withConnector(config, fn)`**：用给定的 `ConnectorConfig` 连接第二个连接器，运行 `fn`，并始终断开 —— 用它替代手写的 connect / try / finally
- **标准测试数据**：`users` 表（id、name、email、age）+ `orders` 表（id、user_id、amount）+ `test_schema.products`

新增数据库连接器测试时，继承该类并实现：
- `createContainer()` —— 启动 Testcontainers 实例
- `createConnector()` —— 创建数据库连接器
- `setupTestData(connector)` —— 填充测试表

MySQL 和 MariaDB 几乎完全共享：两者都继承 `MySQLFamilyIntegrationTest`（`shared/mysql-family-suite.ts`）并调用 `createFamilyTests(traits)`。适用于两个引擎的测试放在那里；各引擎自己的文件只保留差异部分。

属于数据库引擎而非连接器分支的行为（窗口函数、JSON 运算符、存储引擎……）不在这里测试 —— 新的集成测试应指明它所覆盖的连接器代码。

### 其他测试的共享辅助工具

- `src/tools/__tests__/helpers.ts` —— 供工具处理器测试使用的 `createMockConnector()`、`parseToolResponse()`、`describeRequestTracking()`。错误响应包的构造位于 `runToolRequest` 中，并只在 `execute-sql.test.ts` 中测试一次。
- `src/api/__tests__/test-server.ts` —— `startApiServer(routes)` 在临时端口上提供 API 处理器。
- `src/__tests__/spawn-http-server.ts` —— `spawnHttpServer(bindHost?)` 在隔离的工作目录中把真实服务器作为子进程启动。

### 测试夹具

位于 `src/__fixtures__/`：
- `helpers.ts` —— 工具函数：`fixtureTomlPath()`、`loadFixtureConfig()`、`setupManagerWithFixture()`
- `toml/multi-sqlite.toml` —— 三个内存 SQLite 数据库（database_a、database_b、database_c）
- `toml/readonly-maxrows.toml` —— 带 readonly/max_rows 工具配置的 source
- `toml/tunneled-credentials.toml` —— 一个懒连接（从不连接）的 PostgreSQL source，带数据库密码和 SSH 隧道凭据，用于断言 sources API 暴露和隐藏了哪些内容

用法：
```typescript
import { setupManagerWithFixture, FIXTURES } from '../../__fixtures__/helpers.js';
const manager = await setupManagerWithFixture(FIXTURES.MULTI_SQLITE);
// ... 测试 ...
await manager.disconnect();
```

### Mock 模式

单元测试使用 vitest 的 mock：
```typescript
vi.mock('../../connectors/manager.js');  // Mock ConnectorManager
vi.mocked(ConnectorManager.getCurrentConnector).mockReturnValue(mockConnector);
```

SSH 隧道测试会 mock `SSHTunnel.prototype.establish`，以避免真实 SSH 连接，同时测试配置传递。

## 集成测试

集成测试使用 [Testcontainers](https://testcontainers.com/)，在 Docker 中运行真实数据库实例。

### 前提条件

运行集成测试前：
1. Docker 已安装并运行：`docker ps`
2. Docker 内存充足（建议 4GB+，尤其是 SQL Server）
3. 有拉取 Docker 镜像的网络访问

### 数据库镜像

| 数据库 | 镜像 | 说明 |
|----------|-------|-------|
| PostgreSQL | `postgres:15-alpine` | 启动快 |
| MySQL | `@testcontainers/mysql`（`mysql:8.0`） | 支持 IAM 认证测试 |
| MariaDB | `@testcontainers/mariadb`（`mariadb:10.11`） | 支持 IAM 认证测试 |
| SQL Server | `@testcontainers/mssqlserver`（`mssql/server:2019-latest`） | 启动慢（3-5 分钟），需要 4GB+ 内存 |
| Oracle | `@testcontainers/oraclefree`（`gvenzl/oracle-free:23-slim-faststart`） | 拉取约 1.2GB，启动 1-2 分钟，需要 2GB+ 内存 |
| ClickHouse | `@testcontainers/clickhouse`（`clickhouse/clickhouse-server:25.8`） | 启动快；用它自己的套件替代共享的 SQL 执行套件（不支持自增、不支持重复别名） |
| SQLite | 无需容器 | 内存或文件数据库 |

## 故障排查

### 容器启动失败
```bash
docker ps                    # 确认 Docker 正在运行
docker system df             # 检查磁盘空间
docker pull postgres:15-alpine  # 手动拉取镜像
```

### SQL Server 超时
SQL Server 容器启动最慢（3-5 分钟）。单独运行它们，并确保 Docker 有 4GB+ 内存：
```bash
pnpm test src/connectors/__tests__/sqlserver.integration.test.ts
```

### 测试隔离问题
每个集成测试管理自己的容器生命周期。如果容器泄漏，请清理：
```bash
docker ps -a | grep testcontainers  # 查找泄漏的容器
docker container prune               # 清理已停止的容器
```

### `afterAll` 中出现 "Hook timed out in 10000ms"
所有测试都通过，但套件在 `afterAll` 中被标记为失败（在 CI 的 MariaDB 和
postgres-ssh 上出现过）。清理动作是 `container.stop()`，它会执行 `docker stop -t 0`
然后执行 `docker rm -v`（移除数据卷）。在共享的 Docker daemon 上，如果同时还在
拉取/解压 Oracle 或 SQL Server 镜像，这个移除操作可能超过 Vitest 默认的 10 秒钩子
超时。为此集成测试 project 在 `vitest.config.ts` 中设置了 `hookTimeout: 60_000` ——
不要把更短的超时传给 `afterAll`；如果你新增带自己清理逻辑的套件，让它使用 project
默认值而不是 Vitest 默认值。

### CI 失败
CI workflow（`.github/workflows/run-tests.yml`）在 PR 事件中把单元测试和集成测试作为
两个独立的并行 job 运行。单元测试不需要 Docker；集成测试会先验证 Docker 是否可用。
检查具体失败的 job。

## 新增测试

**单元测试**：创建 `src/{module}/__tests__/{name}.test.ts` —— 会被 `pnpm test:unit` 自动运行。

**集成测试**：创建 `src/{module}/__tests__/{name}.integration.test.ts` —— 文件名中的 `integration` 决定了它会进入 `pnpm test:integration`。

**新连接器测试**：继承 `IntegrationTestBase`，实现三个抽象方法，然后在 `describe` 中调用 `registerLifecycle()` 和 `createCommonTests()`。

**优先加一行，而不是加一个测试**：套件的大部分是 `it.each` 表格。当新用例与已有用例只在输入和期望值上不同时，往那张表里加一行，而不是新增一个 `it`。
