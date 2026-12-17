# 02｜记忆审计、重构与遗忘标准操作流程（SOP）

本文给出针对 `MEMORY.md` 膨胀、新旧规则冲突或过时状态残留的四步清理流程。全程遵循**先只读盘点、先断上游生产者、不手改派生投影**三项原则。

---

## 前置条件

1. 新建独立旁聊（例如命名「记忆优化」）执行本流程，避免在已膨胀的主对话或业务旁聊中操作。
2. 明确红线：全程禁止手动编辑 `~/memory/bank/*` 与 `~/dreams/*`。

---

## Phase 0：只读体检与清理清单

在执行任何修改前，只读采集以下基线数据：

1. **常驻文件状态**：检查根目录所有常驻文件（`MEMORY.md`、`AGENTS.md`、`SOUL.md`、`USER.md`、`IDENTITY.md`、`TOOLS.md`、`HEARTBEAT.md`、`PROACTIVE_PREFERENCES.md`）与 `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md` 的体积与条目。
2. **上游生产者清单**：导出全部 `status=active` 的 `tracked goals`（含 `description` 与对应 `GOAL.md`）、全部启用及暂停中的 `cron` 指令、`~/workspace/custom-skills/`、`~/memory/people/`、`~/memory/groups/` 与 `~/memory/shopping/PROFILE.md`。
3. **分类决策表**：将排查出的条目逐一归类为四种处理动作：
   - **保留**：跨任务长期有效的定位、现状与红线，留在 `MEMORY.md`；
   - **下沉**：单项目操作步骤、参数坑点与排障记录，迁入 `~/workspace/goals/<project>/files/` 或 `~/workspace/your_files/`；
   - **软删除**：普通已过时事项，从 `MEMORY.md` 移除并关闭对应 `goal`；
   - **官方 `forget`**：顽固冲突规则、隐私数据、`ALIGNMENT_SYNTHESIS.md` 残留过时指令或安全拦截记录。

---

## Step 1：清理上游生产者与运行时状态

1. **关闭非活跃 `tracked goals`**
   - 将已完成、已暂停或无须持续跟踪的目标状态设为 `completed`（保留历史数据，随时可 `reopen`，立即退出每轮上下文注入）。
2. **刷新保留的 `active goals`**
   - 将保留目标的 `description` 压缩至 **70 字符以内**，仅写现行定位与核心约束；同步更新对应 `GOAL.md`，消除两者口径脱节。
3. **同步修正 `cron` 指令**
   - 删除废弃定时任务；
   - 审查保留 `cron` 的指令正文，清除已被推翻的旧前置条件（如过时的审批要求、已归档的汇报旁聊）。
4. **清理边角常驻与辅助文件**
   - 删除不再使用的 `custom-skills`、`memory/shopping/PROFILE.md` 冗余项，以及过时或重复的 `people/`、`groups/` 页面；
   - 清理 `PROACTIVE_PREFERENCES.md` 中的自相矛盾条目（除非明确需要，保持运行时 `proactivity.settings` 不变）。

---

## Step 2：重构工作区隔离文档（先迁再删）

1. 先盘点 `~/workspace/your_files/` 与 `~/workspace/goals/*/files/` 下的全部现有文档路径与用途。
2. 为每个活跃项目合并出**唯一一份权威操作文档**：
   - 将原散落在 `MEMORY.md` 中的操作细则、命令参数与排障规则迁入该文档；
   - 仅保留面向任务的现行步骤与硬约束，删除历史试错过程与日期流水账；
   - 删除重复草稿与已废弃项目的文档（暂停项目文档可保留在隔离区，零全局上下文开销）。

---

## Step 3：落盘常驻文件并写入显式取代声明

1. 参照 [`templates/zh-CN/`](../../templates/zh-CN/) 落盘新版 `USER.md`、`SOUL.md`、`AGENTS.md` 与 `MEMORY.md`：
   - `MEMORY.md` 保留 `Facts / Preferences / Commitments` 三节结构，顶部放置可见的 Markdown 引用块声明维护约束，目标体积控制在 **6 KB 以内（上限 10 KB）**，项目细则仅留文件路径指针。
2. **显式建立 PostgreSQL 取代链（关键步骤）**：
   - 针对所有「新规则推翻旧规则」的条目，在当日日记（`~/memory/YYYY-MM-DD.md`）中显式写入取代声明：
     ```markdown
     - [取代旧规则] <项目名> 的常规异常重启由助手自主执行，无需事前审批（取代此前单次临时暂停要求）。
     ```
   - 下一轮每小时 `upkeep` 抽取到该条记录后，会在 `memory.claims` 中将旧断言标记为 `superseded`，阻断旧规则被检索召回。

---

## Step 4：按需执行官方 `forget` 与会话收尾

### 软删除 vs 官方 `forget` 选择标准

| 方式 | 适用对象 | 作用范围 | 副作用 |
| :--- | :--- | :--- | :--- |
| **软删除** | 普通已结束项目、无冲突的旧事项 | `MEMORY.md`、`tracked goals`、`cron` | 无 |
| **官方内置 `forget` 技能** | 反复复发的旧规则冲突、敏感隐私、`ALIGNMENT_SYNTHESIS.md` 过时继承项、安全拦截污染 | 上游日记片段、关联文件、派生投影、PostgreSQL `claims` 与向量索引 | **每次执行会重置 Feed 从邮件/日历学到的兴趣** |

**执行要点**：
- `forget` 为两阶段流程：先只读 planner 输出受影响文件、claim 数量与清理计划，人工核对确认后再执行；
- 若有多个主题需物理清除，集中列齐并在同一轮连续执行，避免多次触发 Feed 重置；
- 若需清除 `ALIGNMENT_SYNTHESIS.md` 中的过时偏好或边界，先定位其在历史日记与 `memory.claims` 中的原始来源行，再对其发起窄范围 `forget`。

### 收尾与验证
1. **归档或 `/clear` 历史重度长对话**：切断后台提取继续扫描旧对话上下文的来源；本轮优化完成后同时归档「记忆优化」旁聊。
2. **避免在对话中大段复述规则全文**：防止 `upkeep` 将刚整理的规则重复写入当日日记。
3. **48 小时复核**：经过 2–3 轮 `upkeep` 与 1–2 次夜间 `Dreaming` 后，复查 `MEMORY.md` 体积、`ALIGNMENT_SYNTHESIS.md` 内容与新增日记是否符合路由规范。
