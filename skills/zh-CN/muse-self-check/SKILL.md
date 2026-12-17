---
name: muse-self-check
description: Perform a safe, read-only health audit and guided cleanup of Muse's own memory files, active tracked goals, cron instructions, alignment synthesis drift, and context-usage habits. Use when the user asks to check whether Muse's memory is bloated, audit standing files, prevent cognitive degradation, or set up recurring memory patrols.
---

# Muse Self-Check（内置轻量自检与维护）

本技能用于对 Muse 的常驻文件、上游生产者、派生对齐文件与上下文习惯执行**只读审计**，并在用户确认后按标准顺序执行清理。

## 硬性红线

1. **禁止手动编辑运行时派生文件**：严禁直接修改 `~/memory/bank/*` 与 `~/dreams/*`（包括 `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md`）。如需清除派生投影中的过时条目，仅可清理上游源并在用户确认后调用官方内置 `forget` 技能。
2. **只读先行，确认后执行**：审计阶段不修改任何文件、不改 `goal` 状态、不删 `cron`、不调用 `forget`。必须先输出清单与建议，获用户明确批准后再分步执行。
3. **不擅自改动运行时 `proactivity.settings`**：若发现 `~/PROACTIVE_PREFERENCES.md` 与运行时设置不一致，先报告差异由用户决定。
4. **严格隔离一次性安全拦截**：单次平台安全拦截或工具调用被移除，不得写入 `MEMORY.md`、每日日记或项目文档。

---

## Phase 1：只读审计清单

以最小足够输出核查以下 6 项：

1. **常驻根目录文件**
   - 检查 `~/MEMORY.md`、`~/AGENTS.md`、`~/SOUL.md`、`~/USER.md`、`~/IDENTITY.md`、`~/TOOLS.md`、`~/HEARTBEAT.md`、`~/PROACTIVE_PREFERENCES.md` 的文件大小与内容结构。
   - 重点排查 `~/MEMORY.md` 是否超过 6 KB（上限 10 KB），是否混入每日流水、瞬时数值、分号堆叠长段、互相矛盾的新旧条款、代词漂移或误升格的临时停手限制。
2. **运行时派生对齐文件**
   - 只读检查 `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md`，排查已过时的项目边界、已要求遗忘主题的回流，或与现行规则冲突的旧指令。
3. **上游生产者**
   - 列出所有 `status=active` 的 `tracked goals`（核查 `description` 是否超过 70 字符、是否包含已完成/已暂停的僵尸目标、对应 `GOAL.md` 是否脱节）。
   - 列出所有启用的 `cron`（核查指令正文是否残留旧前置审批、已推翻规则或已归档汇报渠道）。
4. **旁路记忆与自定义技能**
   - 检查 `~/workspace/custom-skills/`（避免将单项目手册写成 custom skill 占用每轮注入）。
   - 检查 `~/memory/people/`、`~/memory/groups/` 与 `~/memory/shopping/PROFILE.md` 是否存在过时或冗余页面。
5. **工作区隔离文档**
   - 盘点 `~/workspace/your_files/` 与 `~/workspace/goals/*/files/` 是否存在重复版本、废弃文档或流水日志堆积。
6. **上下文与会话状态**
   - 核查是否存在长期未清理的重度长旁聊，以及 `AGENTS.md` 是否已包含日志截断、`memory_search` 设参、重排查前置委派子代理等控费规范。

---

## Phase 2：输出决策报告

按三部分输出结果：
1. **基线摘要**：常驻文件体积、活跃 `goal` 与 `cron` 数量、主要问题点。
2. **分类处理建议**：每项标注 `保留精简`、`下沉至项目手册`、`软删除（改文档+关 goal）` 或 `官方 forget（注明会重置 Feed 兴趣）`。
3. **确认请求**：列出待执行的变更清单，等待用户批准后再进入 Phase 3。

---

## Phase 3：获批后分步执行

严格按顺序执行，防止旧内容被上游重新写回：

1. **切断上游生产者**：关闭非活跃 `tracked goals`（设为 `completed`），精简保留 goal 的 `description`（≤ 70 字符）并同步 `GOAL.md`，修正过期 `cron` 指令。
2. **先迁再删项目文档**：将单项目细则整合到 `~/workspace/your_files/` 或 `~/workspace/goals/<project>/files/` 的唯一权威文档中，删除重复草稿。
3. **落盘常驻文件并写取代声明**：
   - 更新常驻文件（`MEMORY.md` 顶部使用可见 Markdown 引用块声明维护约束，保留 `Facts / Preferences / Commitments` 结构，仅保留定位、现状、红线与文档路径指针）。
   - 对被推翻的旧规则，在当日日记显式写入 `[取代旧规则]` 条目，推动下一轮 `upkeep` 更新 PostgreSQL 中的 `superseded` 取代链。
4. **集中执行 `forget` 与收尾**：
   - 仅对用户勾选需物理清除的主题执行官方 `forget`（两阶段确认，集中执行以减少 Feed 重置次数）。
   - 提醒用户归档或 `/clear` 重度老旁聊，按需配置每周 2–3 次的静默只读巡检定时任务。
