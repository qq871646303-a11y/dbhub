---
name: fix-bug
description: 当收到 GitHub issue URL 或编号，需要调查并实现修复时使用。触发场景包括"修复 issue""修 bug""fix #123"、GitHub issue URL，或任何要求解决 GitHub issue 中所报问题的请求。被要求调查错误、诊断失败或调试 DBHub 中的异常行为时也会触发。
---

# 根据 GitHub Issue 修复 Bug

把 GitHub issue 转化为 DBHub 代码库中可用修复的系统化工作流。

## 工作流

1. **获取** → 2. **分析** → 3. **定位** → 4. **复现** → 5. **规划** → 6. **实现** → 7. **验证** → 8. **PR**

## 第 1 步：获取 Issue

```bash
# 来自 URL：https://github.com/owner/repo/issues/123
gh issue view 123 --json title,body,labels,comments,state

# 来自其他仓库
gh issue view 123 --repo owner/repo --json title,body,labels,comments,state
```

| 输入 | 获取方式 |
|-------|-------------|
| `https://github.com/owner/repo/issues/42` | `gh issue view 42 --repo owner/repo` |
| `#42` 或 `42` | `gh issue view 42`（当前仓库） |
| `owner/repo#42` | `gh issue view 42 --repo owner/repo` |

## 第 2 步：分析 Issue

从 issue 中提取：
- **哪里坏了**：期望行为与实际行为
- **复现步骤**：如何触发该 bug
- **环境**：数据库类型、连接方式（DSN、SSH 隧道、TOML 配置）、传输方式（stdio/HTTP）
- **标签/评论**：可能揭示受影响区域或此前的调查
- **关联 PR/issue**：检查相关上下文

## 第 3 步：定位相关代码

利用 issue 细节判断代码库的哪一部分受影响。DBHub 有清晰的模块化结构 —— 大多数 bug 属于以下区域之一：

| Bug 类别 | 查看位置 | 关键文件 |
|-------------|--------------|-----------|
| 连接失败 | 连接器实现 | `src/connectors/{db-type}/index.ts`、`src/connectors/manager.ts` |
| SQL 执行错误 | 工具处理器 | `src/tools/execute-sql.ts`、`src/utils/tool-handler-helpers.ts` |
| Schema/表列表 | 搜索工具 | `src/tools/search-objects.ts` |
| DSN 解析问题 | 解析器逻辑 | `src/connectors/{db-type}/index.ts`（DSNParser）、`src/utils/dsn-obfuscate.ts`、`src/utils/safe-url.ts` |
| SSH 隧道问题 | 隧道工具 | `src/utils/ssh-tunnel.ts`、`src/utils/ssh-config-parser.ts` |
| TOML 配置问题 | 配置加载 | `src/config/toml-loader.ts`、`src/types/config.ts` |
| 多数据库路由 | 管理器与工具 | `src/connectors/manager.ts`、`src/utils/tool-handler-helpers.ts` |
| 自定义工具问题 | 自定义处理器 | `src/tools/custom-tool-handler.ts`、`src/tools/registry.ts` |
| HTTP 传输 | 服务器搭建 | `src/server.ts` |
| 只读违规 | SQL 校验 | `src/utils/sql-access-policy.ts`（判定管线）、`src/utils/allowed-keywords.ts`、`src/utils/sql-parser.ts`、`src/utils/readonly-transaction.ts` |
| 行数限制 | SQL 改写 | `src/utils/sql-row-limiter.ts` |
| 执行计划 / 健康指标 | 按需开启的工具 | `src/tools/explain-sql.ts`、`src/tools/health-check.ts`、`src/connectors/{db-type}/index.ts` |
| 工具名、描述、API 工具列表 | 工具元数据 | `src/utils/tool-metadata.ts`、`src/tools/index.ts`、`src/tools/builtin-tools.ts` |
| API 端点问题 | API 处理器 | `src/api/sources.ts`、`src/api/requests.ts` |
| AWS IAM 认证 | Token 签名 | `src/utils/aws-rds-signer.ts` |

搜索 issue 中提到的错误消息、函数名或文件路径。沿着代码路径从入口追踪到失败点。

## 第 4 步：复现

**如果该区域已有集成测试：**
编写一个能捕获该 bug 的失败测试。DBHub 的测试基础设施让这件事很直接：
- 数据库连接器 bug → 扩展 `src/connectors/__tests__/` 中已有的集成测试
- 工具函数 bug → 在 `src/utils/__tests__/` 中已有的单元测试里加用例
- 工具处理器 bug → 加到 `src/tools/__tests__/`
- 配置 bug → 加到 `src/config/__tests__/`

多数据库或 readonly/max_rows 场景可使用 `src/__fixtures__/` 中的测试夹具。

**如果没有适用的测试基础设施：**
追踪代码路径，通过阅读确认逻辑缺陷。

## 第 5 步：规划修复

对于非简单修复（多文件、有架构影响）：使用 `EnterPlanMode`。

对于简单修复（单个函数、根因明确）：直接进行。

## 第 6 步：实现

- 修复根因，而不只是症状
- 保持改动最小、聚焦
- 遵循现有代码约定（代码风格见 CLAUDE.md）
- 任何数据库操作都使用参数化查询
- 适当处用 zod schema 校验输入

## 第 7 步：验证

运行相关测试确认修复：
```bash
pnpm test:unit                    # 快速检查 —— 不需要 Docker
pnpm test src/path/to/test.ts     # 运行特定测试文件
pnpm test:integration             # 如需要，运行完整集成测试套件
```

检查：
- 失败测试（如果写了）现在通过
- 没有现有测试回归
- diff 完整解决了 issue

## 第 8 步：创建 PR

1. **创建分支**：
   ```bash
   git checkout -b fix/issue-123
   ```

2. **提交改动**并引用 issue。本仓库使用 Conventional Commits（`fix: …`，可选 scope：`fix(mysql): …`）：
   ```bash
   git add <changed-files>
   git commit -m "$(cat <<'EOF'
   fix: <short description>

   Closes #123
   EOF
   )"
   ```

3. **推送并创建 PR**：
   ```bash
   git push -u origin fix/issue-123
   gh pr create --title "fix: <short description>" --body "$(cat <<'EOF'
   ## Summary
   <What was broken and how this fixes it>

   ## Changes
   <Bullet list of changes>

   Closes #123

   ## Test plan
   - [ ] Existing tests pass
   - [ ] New test covers the bug scenario (if applicable)
   EOF
   )"
   ```

4. **把 PR URL 返回给用户**。

## 常见错误

- **只修症状不修根因**：打补丁前先追踪完整代码路径
- **跳过复现**：没有复现的修复只是猜测
- **范围蔓延**：只修所报问题，不要重构周边代码
- **遗漏边界情况**：检查修复是否覆盖评论中提到的相关场景
- **没有用正确的数据库测试**：如果 bug 与特定数据库相关，就用该连接器测试
