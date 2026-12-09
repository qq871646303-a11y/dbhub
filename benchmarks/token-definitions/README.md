# 数据库 MCP 工具定义基准测试

抓取于 2026 年 11 月 21 日，环境为 macOS arm64、Node.js 24.1.0。当天核对了已发布的 npm 版本：DBHub 2.0.1、MCP Toolbox 1.18.0、Supabase MCP 0.19.0。

## 重新统计已保存的 schema

```bash
cd benchmarks/token-definitions
npm ci
node count.mjs
```

预期总数：DBHub **261**、Toolbox **3,901**、Supabase **6,982**。

`count.mjs` 只从每个工具中选择 `name`、`description` 和 `inputSchema`，按名称排序工具并递归排序对象键，然后用 `js-tiktoken@1.0.21` 的 `cl100k_base` 统计紧凑 JSON 数组。schema 内部的数组顺序保持不变。计入统计的 payload 不添加空白或尾随换行。每个结果包含其 payload 的 SHA-256 以及单独的各工具计数。数组总数直接统计，而不是由各工具计数相加得出。

这些是此表示形式和编码下的精确计数，不是 Claude 的 token 数、API 计费数或总会话开销。注解、输出 schema、指令、客户端包装层和工具结果均被排除。原始快照保留服务器返回的字段，以便读者检查被排除的内容。

## 重新抓取

抓取脚本只初始化服务器并调用 `tools/list`；它从不调用任何工具。它会跟随分页，并在工具列表为空时失败。它会覆盖三个快照，因此接受新运行前请检查 diff。

为 Toolbox 启动一个隔离的 PostgreSQL 实例：

```bash
docker run -d --rm --name dbhub-token-benchmark-postgres \
  -e POSTGRES_PASSWORD=benchmark \
  -p 127.0.0.1:55439:5432 postgres:17-alpine
npm run capture -- mcp.example.json
node count.mjs > results.json
docker stop dbhub-token-benchmark-postgres
```

`mcp.example.json` 固定了每个 npm 服务器的版本。DBHub 使用 `--demo`；Toolbox 使用 `--prebuilt postgres`。Supabase 使用其本地 stdio 服务器，没有项目限制、只读标志或功能过滤。0.19.0 版本接受占位访问 token 用于发现，因此不需要真实凭据。没有执行任何 Supabase 工具。未测量托管的 Supabase 端点。

原始抓取使用的是本地安装的这些确切 npm 版本，而不是 npx。PostgreSQL 镜像摘要为 `sha256:526f86d93c6ea08fd3f1fe5605650cacc781b2c6013169a0ad8f42c7d3d84f32`。PostgreSQL 是空的；其数据不属于被测定义的一部分。

## 为什么不直接采用 Claude Code 报告中的总和？

`claude-context.txt` 保留了 Claude Code 2.1.330 的诊断报告，运行时 `ENABLE_TOOL_SEARCH=false`，三个服务器通过 `--mcp-config` 加载，并使用 `--strict-mcp-config --setting-sources '' --no-session-persistence -p /context`。它是佐证材料，不是发布总数的来源。它把用量标记为估算值，并将 `create_notebook` 四舍五入为 `1.5k`，因此显示的行无法得出精确的 Supabase 总数。不需要模型提示或数据库查询。

旧文章使用的是 Claude Code 估算值。其数字与当前分词器计数不应被当作历史削减幅度来比较。
