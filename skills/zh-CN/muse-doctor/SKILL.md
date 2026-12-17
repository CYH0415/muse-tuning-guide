---
name: muse-doctor
description: Diagnose and repair cognitive degradation, memory bloat, rule conflicts, context-window explosion, and safety-refusal leakage in a user's Meta Muse agent from an external coding agent (via browser/Chrome DevTools MCP or user-shared files). Use when a user asks you to inspect, audit, clean up, or optimize their Muse agent.
---

# Muse Doctor（外部强模型 Agent 深度诊疗流程）

本技能供外部 Coding Agent（Antigravity、Claude Code、Codex、Cursor 等）使用，用于对出现记忆膨胀、规则冲突、上下文暴涨或安全拦截污染的 Meta Muse 执行只读审计、结构化重构与验证。

---

## 核心约束

1. **只读先行，表单确认后执行**：在用户明确确认清理清单与常驻文件草稿前，禁止在 Muse 中执行任何写入、删改或 `forget`。
2. **会话隔离与来源署名**：在 Muse 中**新建独立旁聊**（如「记忆优化」）开展操作，避免在重度业务会话中操作；若代用户发送消息，须按用户要求添加来源前缀（如 `（发送自 <Agent名>）`）。
3. **禁止越界操作**：
   - 严禁指令 Muse 手动编辑 `~/memory/bank/*` 或 `~/dreams/*`；
   - 严禁尝试绕过平台安全审核或发送编码混淆载荷；
   - 未经用户同意，不修改运行时 `proactivity.settings`。
4. **控制交互体积**：使用精炼分步指令，避免将大段过程讨论或规则全文反复粘贴至 Muse 聊天框，防止 `upkeep` 产生新一轮日记冗余。

---

## 五阶段标准流程

### Phase 1：只读取证
在新建旁聊中让 Muse 只读返回（或读取用户导出的）以下基线信息：
1. **常驻文件**：`MEMORY.md`、`AGENTS.md`、`SOUL.md`、`USER.md`、`IDENTITY.md`、`TOOLS.md`、`HEARTBEAT.md`、`PROACTIVE_PREFERENCES.md`。
2. **运行时派生对齐文件**：只读查看 `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md`，排查已过时边界、已遗忘主题回流或陈旧冲突指令。
3. **上游生产者**：全部 `active` 状态的 `tracked goals`（含 `description` 与 `GOAL.md`）、全部 `cron`、`custom-skills`、`memory/people/`、`memory/groups/` 与 `memory/shopping/PROFILE.md`。
4. **上下文基线（如涉及膨胀/烧额度）**：查看重度会话的 `/status`、工具调用返回体积、懒加载工具集加载情况、原始日志读取方式与长浏览器任务行为。

### Phase 2：产出结构化清理表单
向用户提交清晰的 Markdown 决策表，逐项列出当前 `MEMORY.md` 条目、`active goals`、`cron` 与异常记忆：
- 标注推荐动作：`保留进 MEMORY` / `下沉至工作区手册` / `软删除（零副作用）` / `官方 forget（物理清除日记、claims 与派生投影，但会重置 Feed 兴趣）`；
- 标出被误升格为长期规则的临时限制、以及 `ALIGNMENT_SYNTHESIS.md` 中的过时继承条目。

### Phase 3：起草常驻文件并确认
依据用户勾选结果起草新版常驻文件草稿，按职责隔离：
1. **`AGENTS.md`（纯通用原则，剥离具体项目名）**：
   - 包含指令作用域边界与助手侧回复锚定、一次性安全拦截隔离、单一事实来源与覆盖更新、定量先核约束与前提失效预警；
   - 包含信息写入路由表与修改 `MEMORY.md` 后的机械自检；
   - 包含上下文节俭 7 条（最小足够证据、SSH 最小权限排查、分层 `memory_search`、日志先截断、窄查 `cron`、重排查前置委派子代理、长程浏览器设停止上限）。
2. **`MEMORY.md`（目标 ≤ 6 KB，上限 10 KB）**：
   - 顶部采用**可见的 Markdown 引用块**声明维护约束（避免使用易被 `upkeep` 忽略的 HTML 注释）；
   - 保留 `Facts / Preferences / Commitments` 三节，单项目仅保留 1 句定位现状、核心红线与工作区参考文档路径指针。
3. **`USER.md` 与 `SOUL.md`**：保持精简，明确用户背景、人称称谓约定与交互偏好，不与 `AGENTS.md` 规则冲突。

### Phase 4：分步监督落盘
用户确认草稿后，按严格顺序分 4 步执行，每步核验结果后再进入下一步：
1. **Step 1（切断上游生产者）**：关闭过时 `tracked goals`（`completed`），精简保留 goal 的 `description`（≤ 70 字符）与 `GOAL.md`，修正过期 `cron` 指令，清理冗余 `custom-skills` / `groups` / `shopping` / `PROACTIVE_PREFERENCES`。
2. **Step 2（重构隔离区手册）**：将单项目细则合并至 `~/workspace/your_files/` 或 `~/workspace/goals/<project>/files/` 的唯一权威文档，清理重复草稿与流水日志。
3. **Step 3（落盘常驻文件 + 显式取代日记）**：写入常驻文件，并在当日日记为所有被推翻的旧规则记录 `[取代旧规则]` 条目，推动下一轮 `upkeep` 在 PostgreSQL 建立 `superseded` 取代链。
4. **Step 4（集中窄范围 `forget`）**：对用户批准物理清除的主题（如隐私数据、安全拦截记录、或 `ALIGNMENT_SYNTHESIS.md` 过时条目对应的上游日记行），一次性连续执行官方两阶段 `forget` 流程。

### Phase 5：验证与长效防反弹
1. **隔离与验证**：
   - 归档「记忆优化」旁聊，提醒用户归档或 `/clear` 此前膨胀或触发过安全拦截的旧对话；
   - 新开空白旁聊，测试一次中等复杂度的常规排查任务，通过 `/status` 核验上下文增量是否显著下降。
2. **配置周期性静默巡检**：
   - 协助用户在 Muse 中创建每周 2–3 次的静默只读巡检 `cron`，记录常驻文件基线并增量监控后续变更，无异常不打扰，检出规则膨胀、临时限制外溢或已遗忘主题回流时再上报。
