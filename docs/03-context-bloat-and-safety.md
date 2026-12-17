# 03 | Context-Window Frugality, Safety-Refusal Isolation & Anti-Regression

This document covers the mechanics behind rapid context bloat, verified frugality rules, minimizing and isolating platform safety refusals, and long-term anti-regression safeguards.

---

## 1. Context Bloat Mechanics & Benchmarks

### 1.1 Primary Sources of Bloat
Measured via `/status` and tool-payload audits, an empty side chat starts at a fixed baseline of roughly **69K tokens** (~95% platform system prompt and built-in skill catalog overhead). Rapid per-turn growth comes from four avoidable sources:

1. **Whole-toolset lazy schema retention**: Calling a lazy-loaded tool (such as `cron`/`chat` or `tracking`) loads the entire toolset's schema (tens of KB of characters) into conversation history, where it persists until auto-compaction (~272K tokens).
2. **Untruncated command and log output**: Pulling full logs or large files via shell/SSH can add tens of thousands of characters in a single turn.
3. **Redundant full listings**: Re-listing all crons or re-reading recently inspected files within the same session.
4. **Unbounded `memory_search`**: Firing multiple broad queries with high result limits on routine checks.

In addition, **long-running browser tasks** execute in an isolated channel (protecting the parent chat's context window) but still consume total account token quota; uncapped browser loops can burn tens of millions of tokens.

### 1.2 Seven Context-Frugality Rules (Implemented in [`templates/AGENTS.md`](../templates/AGENTS.md))

1. **Minimum sufficient evidence & parallel tool calls**: Choose the smallest query that confirms the conclusion; parallelize independent tool calls to reduce sequential turns.
2. **Filter and truncate before reading**: Use `wc -l`, `grep`, and `tail -n 30..50` before reading server logs, long files, or database outputs.
3. **Stratified `memory_search` parameters**: Use 1 targeted query with `maxResults` = 1–2 for routine checks; use 1–2 queries with `maxResults` ≤ 3 only when cross-topic historical recall is genuinely needed.
4. **Narrow cron queries & selective tracking updates**: Query specific crons by name, avoid re-reading content already in context, and update `tracking` only on material phase changes.
5. **Pre-delegate heavy multi-tool work to subagents**: Subagents inherit the parent's current context at launch. For heavy tasks (multi-log inspection, DB queries, bulk cron maintenance), delegate to a subagent **before** loading those lazy toolsets in the parent chat and return only a brief summary. Avoid spawning subagents from an already bloated parent chat unless total cost is justified; handle minor single edits directly.
6. **Cap long-running browser tasks**: Split browser workflows into stages with explicit step or time caps.
7. **Active session lifecycle management**: Monitor occupancy with `/status`; run `/compact`, `/clear`, or archive and open a fresh side chat when switching tasks or when context grows heavy.

### 1.3 Verified Blind A/B Benchmark (Comparable Container/Log/Cron Inspection)

| Metric | Before Frugality Rules | After Frugality Rules | Reduction |
| :--- | :--- | :--- | :--- |
| Context delta per inspection | +69.5K tokens | +16.8K tokens | -75.8% |
| Cumulative session input tokens | 3.41M tokens | 403K tokens | -88.2% |

---

## 2. Minimizing & Isolating Platform Safety Refusals

During server troubleshooting, certain command patterns can trigger platform safety classifiers and terminate a turn. Handle this on two levels: **reducing false positives** and **preventing memory contamination**.

### 2.1 Least-Privilege Read-Only SSH Hygiene
Bundling broad host-enumeration commands in a single SSH call (e.g., combining `ps aux`, `sudo ss -tlnp`, `crontab -l`, and `ls /home`)—especially invoking password-prompting `sudo` over non-interactive SSH—can trip network-discovery or privilege-escalation classifiers.

**Guidelines**:
- Restrict read-only SSH checks to the specific service or container relevant to the current task (related checks may share one connection).
- Do not bundle broad host port scans, user enumerations, or full crontab dumps without cause.
- Never call password-prompting `sudo` in non-interactive SSH. If a full host inventory is explicitly requested, stage it unprivileged first and escalate only when justified.

### 2.2 Strict Isolation of One-Time Refusals
When a platform safety block or tool removal occurs:
1. **Standing rule (`AGENTS.md`)**: Treat any single safety refusal or removed tool call as scoped strictly to that specific turn/request. Never write it into daily logs, `MEMORY.md`, or project docs, and never extrapolate it into a permanent restriction on legitimate tasks.
2. **Cut off background extraction**: Immediately `/clear` or archive the thread that experienced the refusal once handled so background `upkeep` stops scanning it.
3. **Targeted cleanup if leaked**: If the refusal was already written into today's daily log, run a narrow `forget` on those lines.

---

## 3. Long-Term Anti-Regression Safeguards

Because background `upkeep` continuously writes to `MEMORY.md`, maintain stability with four lightweight guardrails:

1. **Assistant-side temporary-scope anchoring (`AGENTS.md`)**
   - When the user issues an ad-hoc pause or restriction ("hold off", "don't start it") without stating it is permanent, instruct Muse to echo explicitly in its confirmation reply: *"Understood—paused for this instance only; standing automation rules remain unchanged."* Recording that scope directly in the transcript prevents `upkeep` from promoting a temporary stop into a global gate.
2. **Visible Markdown blockquote header in `MEMORY.md`**
   - HTML comments (`<!-- ... -->`) are frequently ignored by background `upkeep`. Place a visible top-level Markdown blockquote (`>`) declaring the size cap, routing rules, and formatting constraints (see [`templates/MEMORY.md`](../templates/MEMORY.md)).
3. **Post-edit mechanical self-check (`AGENTS.md`)**
   - After any edit to `MEMORY.md`, check four conditions: size ≤ 6 KB (hard cap 10 KB), zero daily logs or transient counters, no multi-topic semicolon-stacked bullets or contradictory old lines, and consistent pronoun usage.
4. **Recurring silent read-only patrol cron (2–3× per week)**
   - Configure a scheduled read-only patrol using [`templates/patrol-cron-prompt.md`](../templates/patrol-cron-prompt.md) (e.g., Mon/Wed/Fri at 21:00) comparing against a baseline snapshot and the last two days of daily logs. Stay completely silent when clean; alert only on routing violations, bloat, leaked temporary stops, or reappearing forgotten topics.

---

## 4. Model Boundaries & Task Division

Memory hygiene and context frugality eliminate **state-induced degradation**, not underlying model capability limits. Recommended division of labor:

- **Well suited for Muse**: Continuous monitoring, deterministic routine ops, information gathering with objective summaries, todo maintenance, and document organization.
- **Better handled by stronger local models / coding agents**: Source-code edits, complex PR review drafting, multi-constraint quantitative analysis, and non-trivial script development.
- **Topic-isolated side chats**: Keep distinct domains (e.g., server operations vs. repository code review) in separate side chats.
