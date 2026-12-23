# FishAgent 项目协作规则

本文件是仓库根目录唯一的代理协作入口与项目级强约束，修改代码、测试、配置或文档前必读。通用服务器 Git、PR、提交、发布与代码质量规范遵循全局策略 `/home/claude/.config/server-development-consensus/SERVER-DEVELOPMENT-CONSENSUS.md`；本文件仅保留 FishAgent 专属规则与门禁。

## 多 Agent 协作：独立 Worktree、PR 与全局 Merge Lock（强制规则）

所有 agent、子 agent 与人工协作者必须遵守 [`docs/15-multi-agent-collaboration.md`](docs/15-multi-agent-collaboration.md) 并在 [`docs/agent-worktree-registry.md`](docs/agent-worktree-registry.md) 登记：

1. 开始写代码、测试、迁移、配置或交付文档前，必须新建独立 worktree 和 feature 分支；禁止直接在 `main` 主 worktree 开发。
2. 必须登记 `agent_id`、`slice_id`、`branch`、`worktree`、`owner`、`created_at`、`status`、`merge_commit`、`cleaned_at`、`notes`。
3. 一个纵向切片仅由单个 agent 写入；其他 agent 只读评审与证据复核，禁止共用 worktree 或并发编辑同一切片。
4. `main` 主 worktree 仅用于快进同步远程 `main`、合后验证与清理；状态/登记文档变更也通过功能分支 PR 提交。发现未登记修改时立即停止同步并保留原改动。
5. 合并前必须在共享 Git common dir 创建原子目录锁 `agent-merge.lock`，在锁区间内核对 PR 门禁、通过 GitHub 合并 PR、快进同步并执行合后验证。锁不能替代或绕过 GitHub `main` 分支保护；禁止本地合并后推送 `main`。
6. 锁目录必须记录 `owner`、`branch`、`worktree`、`acquired_at`、`pid`。发现已有锁时须等待或人工核实 stale lock，禁止绕过锁 merge，不得仅因超时强删有效 owner 的锁。
7. 仅在审核通过、用户授权交付且登记状态改为 `READY_FOR_MERGE` 后，主 agent 才可获取锁并按仓库保护规则合并 PR；合后核对 GitHub 返回的 merge commit 并确认验证通过，再清理已合并 worktree 和分支，登记通过后续文档 PR 回写。
8. 未登记、`IN_PROGRESS`、`READY_FOR_REVIEW`、`BLOCKED` 的 worktree 禁止删除；禁止用 `git reset --hard`、强推或覆盖复制隐藏他人改动。

> 违反独立 worktree、登记或 merge lock 任一条款时不得标记完成。只提交本次代码、测试与正式文档，严禁提交凭证、Cookie、Token、采集档案、截图或临时调试资料。

## 系统用户 ID 池（长期约定）

- 闲鱼官方账号 `1400`（闲小蜜）可能走普通文本 envelope，`source=system` 也用于普通买家外部导入，不得仅按正文、昵称、content type 或 `source=system` 判定系统身份。
- 池配置独立维护于 `runtime-config/xianyu-system-users.json`（`{"version":1,"userIds":["1400"]}`，模板 [`apps/api/config/xianyu-system-users.example.json`](apps/api/config/xianyu-system-users.example.json)），忽略 Git；禁止将运营增删变成代码提交或重新部署，不设页面配置入口。
- API 与 Worker 通过 `XIANYU_SYSTEM_USERS_FILE` 共享同一文件（只读挂载目录）。消息分类、AI 入口、每段 AI 外发及旧 outbox 恢复均检查最新有效池；池内用户绝不触发 AI，历史误分的 buyer/text 也必须拦截。
- 仅精确匹配正整数字符串（允许规范化 `@goofish`），禁止昵称/正文/子串匹配或提升为可信订单事件。人工聊天可用；已外发保留记录，未发任务终止后不因移出池复活。
- 部署仅在文件缺失时排他初始化，绝不覆盖已有/坏/空文件；完整校验后才替换快照，热更新异常保留 last-good 并报错，冷启动无有效配置时 AI fail-closed（不阻断导入与人工聊天）；回滚保留运行文件并提示旧版风险。
- 维护与校验见 [`README.md`](README.md)（“系统用户 ID 池”）；改动须测试动态增删、原子替换、坏配置、历史错分、outbox 重放、发送前热更新与普通买家正例。

## 会话验证审计与生产发布约束

- 处理逐星智能会话、挑战验证或生产发布前，先读 [`docs/operations/account-session-audit-20261024.md`](docs/operations/account-session-audit-20261024.md)、[`docs/operations/session-cookie-fix-release-20261024.md`](docs/operations/session-cookie-fix-release-20261024.md)、[`docs/operations/account-session-final-verification-20261025.md`](docs/operations/account-session-final-verification-20261025.md)，并核验实时状态与心跳，不得据旧 PASS 宣称恢复。
- 历史隔离会话与腾讯云临时 IM 不等于生产恢复；生产自动过挑战尚未验收，不得将人工操作、HTTP 200 或强改状态当作自动成功。
- 禁止直接导入实验凭证；生产代码仅来自 `origin/main` 并经既有 Actions 与统一脚本部署，严禁手改服务器源码。原始采集保留本地 `artifacts/slider-recording`，不提交敏感/生产数据。

## 工程架构与运行时约束

- **高保真与视觉门禁**：前端交付须对齐 `SellerAgent` 原型与 [`xianyu-admin-design-style/assets/design-tokens.json`](xianyu-admin-design-style/assets/design-tokens.json)，提供路由/状态矩阵、`1440×900` 与 `390×844` 截图（含 loading/empty/error/forbidden/disabled/success/submitting）、偏差记录与独立复核；开发壳、Mock 或 HTTP 200 仅算基础健康，缺项标“部分验证”或 `BLOCKED`（历史复盘与完整清单见 [`docs/incident-lessons.md`](docs/incident-lessons.md)）。
- **错误与风险反馈**：遵循 [`docs/PROJECT_LESSONS.md`](docs/PROJECT_LESSONS.md)，统一走右下角全局 Toast 与中文映射，禁止在页面/表格/属性泄露 `riskCode`、`riskSource`、`error.code` 等原始诊断信息。
- **真实浏览器 E2E（禁用 Playwright）**：走“真实浏览器 → 正式路由 → 真实 API → 测试 DB/容器 → 持久化 → 页面可见”，统一用**本机 Chrome + CDP**，明确不安装/执行 Playwright。参考登录态（`http://localhost:9000/accounts`）必须在已打开且已登录闲鱼的 Chrome profile 打开（无痕、新建 `--user-data-dir`、headless 无效；临时 profile 仅用于隔离自动化 E2E）。
- **本地开发与 Compose**：本地 dev 连 Compose PostgreSQL/Redis/MinIO（`ALLOW_IN_MEMORY=false`），`MemoryStore` 仅 smoke/E2E 显式开启；全 Compose 用 `--profile full`，本地 dev 前停 Compose `api`/`worker` 防抢 `8080`。首次管理员页由 `bootstrapRequired` 驱动（禁硬编码凭证）；健康检查暴露实际 storage kind。
- **商品同步与 DB**：PostgreSQL 部分唯一索引幂等 Upsert 时，`ON CONFLICT` 必须带一致索引谓词；多账号商品页缺 `accountId` 时须显式选择（禁静默选首个 `connected`）；CDP 夹具数（如 29 件）不能替代真实 MTOP 验收，口径冲突提请人工复核。
- **Plan I/O 对齐（禁硬编码）**：Planner、Plan Runtime、Agent/Skill prompt 禁止硬编码工具名集合、动作枚举、业务关键词、固定路由、商品/文件名、验收动作、固定多步顺序或隐式“目标→工具”规则。计划仅来自运行时工具 JSON Schema、版本化 `WorkspaceToolPlanMetadata`、输入事实/绑定与真实输出事件；契约/事实/版本缺失时 fail-closed 并落库可复核错误码。工具分派仅限 adapter 边界（`WorkspaceCommandOrchestrator.executeModelTool()`、`PiSkillManager.executeModelTool()`），不得改写 Plan steps 或充当关键词 fallback/完成条件；parser 与 replay/cache 仅服务既有 adapter。审核须覆盖 7 类上下文审计（任一 Deny 命中即 `BLOCKED`）并核验 Provider wire 剥离内部 `plan` 与确认恢复（见 [`docs/operations/plan-io-alignment-20261008.md`](docs/operations/plan-io-alignment-20261008.md)）。
- **工程基线**：根 `npm` 单一锁文件；前后端严守分层与敏感数据边界；DB 变更必带迁移编号、兼容读写与回滚方案；异步/三方/写操作必定义超时、幂等、重试与可观测性；结论严格区分“已实现/已验证/部分验证/BLOCKED”。

## 验证命令与证据门禁

完整脚本见 [`package.json`](package.json)：

- 全量门禁：`npm run verify`（`typecheck`、`test`、`build`、`test:e2e:chrome`、`test:e2e:chrome:messages`、`test:e2e:chrome:coupons`、`compose:config`、`git diff --check`）
- 常用专项：`npm run typecheck`、`npm test`、`npm run build`、`npm run test:workspace-plan-io`、`npm run verify:agent-dynamics`、`npm run test:products:postgres`、`npm run compose:config`、`git diff --check`
- 切片验证：按改动域执行 `npm run test:e2e:chrome:<slice>` / `npm run test:visual:<slice>`

因环境限制未执行的层级须如实写明未执行项、阻塞原因、影响范围与替代证据，禁止降级为“已通过”。
