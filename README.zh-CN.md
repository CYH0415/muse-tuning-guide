# Muse Tuning Guide

[English](README.md) | **中文**

面向 **Meta Muse** 用户的技术调优文档、脱敏配置模板与诊断 Skill 集合，用于排查和修复长期使用后的记忆膨胀、规则冲突、上下文暴涨及安全拦截污染问题。

本仓库不包含脚本，仅提供机制文档、标准化操作流程（SOP）、常驻文件模板与通用 `SKILL.md`。

---

## 问题与对策索引

| 现象 | 常见根因 | 参考文档 / 模板 |
| :--- | :--- | :--- |
| 单次临时中止（如「先别动」）演变为永久审批门禁 | 临时指令被后台 `upkeep` 抽为长期规则，写入 `MEMORY.md`、`memory.claims` 或旧 `cron` | [01 记忆架构](docs/zh-CN/01-how-muse-memory-works.md) / [03 防反弹机制](docs/zh-CN/03-context-bloat-and-safety.md) |
| 删除 `MEMORY.md` 中的旧规则后反复复发 | 上游生产者（活跃 `tracked goals`、`cron`、旧日记、活跃 `claim`）未同步清理 | [01 记忆架构](docs/zh-CN/01-how-muse-memory-works.md) / [02 清理 SOP](docs/zh-CN/02-cleanup-and-forget.md) |
| 对话轮次不多但上下文体积暴涨、额度消耗过快 | 懒加载工具集按组常驻历史、未截断原始日志、无限制 `memory_search`、长浏览器任务无上限 | [03 上下文控费与拦截隔离](docs/zh-CN/03-context-bloat-and-safety.md) / [`AGENTS.md`](templates/zh-CN/AGENTS.md) |
| 某次排查触发平台安全拦截后，后续合法任务也被拒绝 | 一次性拦截记录进入每日日记或记忆，被外推为长期禁用边界 | [03 上下文控费与拦截隔离](docs/zh-CN/03-context-bloat-and-safety.md) |
| 清理完成数日后 `MEMORY.md` 再次堆积流水账 | HTML 注释被后台 `upkeep` 忽略、缺少写后自检与周期性只读巡检 | [`MEMORY.md` 模板](templates/zh-CN/MEMORY.md) / [静默巡检模板](templates/zh-CN/patrol-cron-prompt.md) |

---

## 使用方式

### 1. 手动执行清理与配置
1. 阅读 [01 记忆架构](docs/zh-CN/01-how-muse-memory-works.md)，确认存储分层与不可手改边界（`~/memory/bank/*`、`~/dreams/*`）。
2. 新建独立旁聊，按 [02 清理 SOP](docs/zh-CN/02-cleanup-and-forget.md) 分四步执行：切断上游生产者 → 重构隔离区项目文档 → 落盘新版常驻文件并写入 `[取代旧规则]` 日记 → 按需执行官方 `forget`。
3. 基于 [`templates/zh-CN/`](templates/zh-CN/) 替换个人内容并配置周期性静默巡检 Cron。

### 2. 使用 Skill 辅助诊断
本仓库提供两份遵循通用 `SKILL.md` 规范的技能文件（中英文同步提供）：
- [`skills/zh-CN/muse-self-check/SKILL.md`](skills/zh-CN/muse-self-check/SKILL.md)（[English](skills/muse-self-check/SKILL.md)）：部署至 Muse 的 `~/workspace/custom-skills/muse-self-check/`，用于轻度臃肿排查与日常维护。
- [`skills/zh-CN/muse-doctor/SKILL.md`](skills/zh-CN/muse-doctor/SKILL.md)（[English](skills/muse-doctor/SKILL.md)）：供外部 Coding Agent（Antigravity、Claude Code、Codex、Cursor 等，配合浏览器工具或导出文件）调用，由强模型执行只读审计、产出勾选清单并监督分步重构。

---

## 仓库结构

```text
muse-tuning-guide/
├── README.md                          # English README
├── README.zh-CN.md                    # 中文 README（本文件）
├── docs/                              # English technical docs
│   └── zh-CN/                         # 中文技术文档
│       ├── 01-how-muse-memory-works.md
│       ├── 02-cleanup-and-forget.md
│       └── 03-context-bloat-and-safety.md
├── templates/                         # English templates
│   └── zh-CN/                         # 中文模板（AGENTS / MEMORY / SOUL / USER / patrol cron）
└── skills/                            # English SKILL.md (muse-self-check / muse-doctor)
    └── zh-CN/                         # 中文 SKILL.md
```

---

## 核心原则

1. **职责隔离**：身份背景归 `USER.md`，交互风格归 `SOUL.md`，通用操作与控费规范归 `AGENTS.md`，跨任务长期事实与指针归 `MEMORY.md`（≤ 6 KB），单项目手册归 `~/workspace/` 隔离区。
2. **先断上游，再清下游**：先关闭或刷新 `tracked goals` 与 `cron`，再覆盖 `MEMORY.md` 并在日记写入 `[取代旧规则]`。
3. **不手改派生投影**：`~/memory/bank/*` 与 `~/dreams/*` 由运行时再生，顽固残留须通过清理上游源并调用官方 `forget` 处理。
4. **控制上下文与会话生命周期**：日志先截断再读，重工具集任务前置委派子代理，定期对膨胀或触发过拦截的对话执行 `/clear` 或归档。
5. **明确模型能力边界**：Muse 侧重持续监控、固定流程与信息汇总；复杂代码修改、评审回复与精密推演交由本地强模型处理。
