# 01｜Muse 记忆系统架构与数据流转

本文说明 Meta Muse 的存储分层、后台异步写入机制、上下文注入边界与文件职责划分，作为记忆清理与防退化配置的底层参考。

---

## 1. 数据流转全景

```mermaid
flowchart TD
    A["对话原文 / 定时任务输出 / 工具返回"] --> B["后台异步生产者（Producers）"]

    subgraph Producers["后台异步引擎"]
        B1["Memory upkeep（每小时）"]
        B2["Relationships（每小时）"]
        B3["Dreaming（每晚/定期）"]
        B4["Studying（每晚）"]
        B5["quiet-moment / follow-up / cron"]
    end
    B --> B1 & B2 & B3 & B4 & B5

    subgraph Storage["双引擎存储层"]
        M1["常驻根目录 MD（可编辑）<br/>MEMORY.md / AGENTS.md / SOUL.md / USER.md"]
        M2["每日日志与关系页<br/>memory/YYYY-MM-DD.md, people/, groups/"]
        M3["运行时派生投影（禁手改）<br/>memory/bank/*, dreams/ALIGNMENT_SYNTHESIS.md"]
        PG["PostgreSQL 结构化索引层<br/>memory.entries + 384维向量<br/>memory.claims（active / superseded）"]
        RT["运行时结构化状态<br/>tracked goals / cron / proactivity.settings"]
    end

    B1 --> M1 & M2 & M3 & PG
    B2 --> M2
    B3 --> M3
    B4 --> RT
    B5 --> M2 & RT

    subgraph Context["单轮对话上下文组成"]
        C1["① 全量自动注入（每轮固定带入）<br/>根目录 MD + ALIGNMENT_SYNTHESIS<br/>+ 活跃 tracked goals 摘要 + proactivity 设置"]
        C2["② 按需混合检索（每条消息自动触发）<br/>检索 PG 向量 / 关键词 / claims（覆盖日记与 MEMORY）"]
    end

    M1 & M3 & RT --> C1
    M1 & M2 & PG --> C2

    W["~/workspace/ 普通工作区文档<br/>your_files/、goals/*/files/、notes/"] -. "默认隔离：不注入、不进检索<br/>仅在显式读取文件时进入单次上下文" .-> C2
```

---

## 2. 核心组件与运行机制

### 2.1 双引擎存储：Markdown + PostgreSQL
Muse 的持久化记忆由文本文件与 PostgreSQL 数据库共同维护：
- **文本层**：根目录常驻文件、`~/memory/YYYY-MM-DD.md`、`~/memory/people/`、`~/memory/groups/` 及运行时派生文件。
- **检索索引层（`memory.entries` / `memory.embeddings` / `runtime.search_documents`）**：将 `MEMORY.md` 与每日日记切片，建立 384 维多语言向量索引与关键词稀疏索引，供每条消息触发的 `memory_search` 调用。
- **结构化断言表（`memory.claims`）**：每小时 `Memory upkeep` 从对话与日记中抽取原子级事实、偏好与规则，记录来源句柄、置信度、生命周期状态（`active` / `superseded`）以及取代指针（`supersedes_claim_id`）。

**推论**：仅删除 `MEMORY.md` 中的旧规则文本，不会自动使 PostgreSQL 中对应的 `active` claim 失效；若无新的取代链或官方 `forget` 清理，旧规则仍可能通过检索重新召回。

### 2.2 上游生产者（Producers）
持续向记忆层写入新日志、简报、状态或断言的组件统称为上游生产者：
- **后台引擎**：`Memory upkeep`（每小时）、`Relationships`（每小时）、`Dreaming`（每晚或定期）、`Studying`（每晚）、`quiet-moment` 与 `follow-up`。
- **任务与状态源**：`cron` 指令、`active` 状态的 `tracked goals`、`heartbeat`。
- **未清理的活跃会话**：长期累积的未归档/未清理对话会持续成为后台抽取源。

**推论**：治理过时规则必须先清理上游生产者（`goal`、`cron`、旧对话），再重写下游文本，否则旧内容会被重新写回。

### 2.3 `tracked goals` 的三载体与注入行为
`tracked goal` 仅存在 `active` 与 `completed` 两种状态（无 `paused` 状态，关闭后可随时 `reopen`），由三部分独立数据构成：
1. `description`（高层说明）：`status=active` 时，前约 70 字符会**每轮全量注入**上下文。
2. `current_state`（单行状态）：不进入每轮自动注入。
3. `~/workspace/goals/<name>/GOAL.md`（工作笔记）：创建时初始化，修改 `description` 时运行时不会自动同步，长期运行后容易与现行规则脱节。

`tracked goal` 本身不执行定时调度（定时执行由 `cron` 承担），主要承担全局状态提醒与每晚 `Studying` 后台研究输入。将已完成或暂停事项设为 `completed`，可立即停止每轮注入且不影响仍在运行的 `cron`。

### 2.4 运行时派生投影（不可手改）
以下两类目录由后台系统定期再生，**禁止手动编辑**：
- `~/memory/bank/*`：后台定期整体再生的只读派生视图。实证 `memory.entries` 与 `memory.claims` 不索引 `bank/` 文件，因此其文件体积既不占用每轮注入，也不污染检索。
- `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md`：**每轮全量注入**，由 `Dreaming` 基于历史对话与累积状态定期重新生成。手工修改会在下次再生时被覆写；此外该文件在再生时会继承历史累积状态，如需清除其中过时指令，须通过清理上游日记源并调用官方 `forget` 技能处理。

### 2.5 运行时主动性配置（`proactivity.settings`）
控制后台主动提醒与免询问授权的权威配置位于运行时 `proactivity.settings`（含 `looks`、`look-back`、`preferences`、`permit/revoke`、`off/paused_until`）。磁盘上的 `~/PROACTIVE_PREFERENCES.md` 属于仅个别技能读取的遗留文件，两者默认不自动双向同步。

### 2.6 工作区隔离边界（`~/workspace/`）
存放在 `~/workspace/your_files/`、`~/workspace/goals/<project>/files/` 或 `~/workspace/notes/` 的普通文档：
- 不进入每轮自动注入；
- 不进入 `memory_search` 检索语料；
- 不被每小时 `upkeep` 直接扫描。

**两个间接泄露路径（须规避）**：
1. 将项目手册封装为 `~/workspace/custom-skills/`（custom skill 的名称与描述会进入每轮注入的技能目录）。
2. 在对话中全文复述操作手册，或将长操作细则硬编码进 `cron` 指令（对话原文与 cron 输出会落入每日日记并被 `upkeep` 抽取）。

标准做法：在 `MEMORY.md` 中仅保留 1 行文件路径指针，执行任务时按需读取文件。

### 2.7 语言一致性
常驻文件注入为纯文本拼接，底层向量索引支持多语言，中文检索与中文 `claim` 抽取均可正常工作。建议常驻文件统一使用单一语言（如全中文），避免中英混写引发的人称代词漂移与规则语义偏差。

---

## 3. 常驻根目录文件职责矩阵

| 文件 | 职责范围 | 准入内容 | 禁止内容 |
| :--- | :--- | :--- | :--- |
| `~/USER.md` | 用户身份与基础上下文 | 称呼、长期背景、设备环境、文档与对话称谓约定 | 临时状态、具体项目操作步骤 |
| `~/SOUL.md` | 交互风格与沟通原则 | 表达方式、协作姿态、通用交互示范 | 具体项目规则、工程排障规范 |
| `~/AGENTS.md` | 通用操作与工程规范 | 作用域规则、写入路由、文档写法、上下文控费、安全边界 | 单个项目的业务细则 |
| `~/MEMORY.md` | 跨任务长期事实索引 | 在跑项目 1 句定位/现状、硬红线、参考文档路径指针（目标 ≤ 6 KB，上限 10 KB） | 每日流水、瞬时数值/余额、试错日志、长操作手册 |
