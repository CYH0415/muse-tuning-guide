# Muse Tuning Guide

**English** | [中文](README.zh-CN.md)

Technical documentation, desensitized configuration templates, and diagnostic skills for **Meta Muse** users to diagnose and resolve memory bloat, conflicting rules, context-window explosion, and safety-refusal leakage over long-term usage.

This repository contains **no scripts**—only architectural reference docs, standard operating procedures (SOPs), standing-file templates, and portable `SKILL.md` definitions.

---

## Symptom-to-Fix Index

| Symptom | Common Root Cause | Reference / Template |
| :--- | :--- | :--- |
| A one-time pause ("don't start it right now") turns into a permanent approval gate | Background `upkeep` promotes a temporary instruction into `MEMORY.md`, `memory.claims`, or a stale `cron` | [01 Architecture](docs/01-how-muse-memory-works.md) / [03 Anti-Regression](docs/03-context-bloat-and-safety.md) |
| Stale rules reappear after deleting them from `MEMORY.md` | Upstream producers (active `tracked goals`, `cron`, old daily logs, active `claims`) were not cleaned first | [01 Architecture](docs/01-how-muse-memory-works.md) / [02 Cleanup SOP](docs/02-cleanup-and-forget.md) |
| Context size spikes and token usage surges after only a few turns | Lazy toolset schemas stay pinned in history, raw logs are pulled untruncated, `memory_search` is unbounded, or browser tasks run uncapped | [03 Context & Safety](docs/03-context-bloat-and-safety.md) / [`AGENTS.md`](templates/AGENTS.md) |
| A single platform safety refusal causes later legitimate tasks to be refused | The refusal is logged in daily notes/memory and extrapolated into a standing restriction | [03 Context & Safety](docs/03-context-bloat-and-safety.md) |
| `MEMORY.md` accumulates daily logs and cluttered bullets again within days | HTML comments are ignored by background `upkeep`; no post-edit self-check or recurring read-only patrol | [`MEMORY.md` Template](templates/MEMORY.md) / [Patrol Prompt](templates/patrol-cron-prompt.md) |

---

## Quick Start

### 1. Manual Cleanup & Setup
1. Read [01 Architecture](docs/01-how-muse-memory-works.md) to verify storage layers and do-not-hand-edit boundaries (`~/memory/bank/*`, `~/dreams/*`).
2. Open a dedicated new side chat and execute the four-step SOP in [02 Cleanup SOP](docs/02-cleanup-and-forget.md): stop upstream producers → consolidate isolated workspace guides → deploy new standing files with explicit superseding entries → run targeted `forget` where needed.
3. Fill in the neutral skeletons in [`templates/`](templates/) and configure a recurring silent memory patrol cron.

### 2. Skill-Assisted Audit & Repair
Two portable `SKILL.md` definitions are provided in both English and Chinese:
- [`skills/muse-self-check/SKILL.md`](skills/muse-self-check/SKILL.md) ([中文](skills/zh-CN/muse-self-check/SKILL.md)): Place under Muse's `~/workspace/custom-skills/muse-self-check/` for lightweight self-audits and ongoing maintenance.
- [`skills/muse-doctor/SKILL.md`](skills/muse-doctor/SKILL.md) ([中文](skills/zh-CN/muse-doctor/SKILL.md)): Load into an external coding agent (Antigravity, Claude Code, Codex, Cursor, etc.) connected via browser tools or exported files to run read-only diagnostics, generate a confirmation checklist, and supervise step-by-step restructuring.

---

## Repository Layout

```text
muse-tuning-guide/
├── README.md                          # English README (this file)
├── README.zh-CN.md                    # Chinese README
├── docs/
│   ├── 01-how-muse-memory-works.md    # Dual-engine storage, producers, derived projections, file roles
│   ├── 02-cleanup-and-forget.md       # Four-step cleanup SOP, superseding chains, soft delete vs forget
│   ├── 03-context-bloat-and-safety.md # Context-saving rules, benchmarks, refusal isolation, anti-regression
│   └── zh-CN/                         # Chinese technical docs
├── templates/
│   ├── AGENTS.md                      # Collaboration rules, routing table, context & safety hygiene
│   ├── MEMORY.md                      # Long-term memory skeleton with visible top blockquote constraints
│   ├── SOUL.md                        # Neutral interaction-style skeleton
│   ├── USER.md                        # Minimal user-context skeleton
│   ├── patrol-cron-prompt.md          # Recurring silent memory patrol cron prompt
│   └── zh-CN/                         # Chinese templates
└── skills/
    ├── muse-self-check/SKILL.md       # Built-in lightweight self-audit skill for Muse
    ├── muse-doctor/SKILL.md           # Deep diagnostic & repair skill for external coding agents
    └── zh-CN/                         # Chinese skills
```

---

## Core Principles

1. **Strict Separation of Responsibilities**: Identity goes in `USER.md`, communication style in `SOUL.md`, cross-task operational & frugality rules in `AGENTS.md`, compact cross-task facts/pointers in `MEMORY.md` (≤ 6 KB target), and per-project manuals in `~/workspace/`.
2. **Upstream Before Downstream**: Close or refresh `tracked goals` and `cron` instructions before rewriting `MEMORY.md`, and write explicit `[Supersedes old rule]` entries in daily logs.
3. **Never Hand-Edit Derived Projections**: `~/memory/bank/*` and `~/dreams/*` are regenerated by the runtime. Clear stale inherited entries via upstream sources and the official `forget` skill.
4. **Manage Context & Session Lifecycle**: Filter/truncate logs before reading, delegate heavy multi-tool jobs to subagents before loading lazy toolsets in the parent chat, and `/clear` or archive bloated or refusal-tainted threads.
5. **Respect Model Boundaries**: Use Muse for continuous monitoring, routine operations, and structured summaries; offload complex code changes, review drafting, and multi-constraint calculations to stronger local models.
