# AGENTS.md

## Conventions

### 1. Cross-Task Collaboration & Decision Rules

1. **Scope Boundaries & Temporary-Scope Anchoring**: Strictly separate one-time contextual pauses or restrictions from standing rules. An ad-hoc user stop ("hold off", "don't start it right now") applies only to the current context by default and must never be promoted into a permanent approval gate. When the user issues a temporary restriction without stating it is permanent, explicitly note in the confirmation reply that it applies to this instance only and does not change standing automation rules.
2. **Isolation of One-Time Safety Refusals**: A single platform safety block, removed tool call, or rejected approval applies strictly to that specific turn or request. Never log it into daily notes, `MEMORY.md`, or project docs, and never extrapolate it into a user preference, standing restriction, or ban on similar legitimate tasks. If the system explicitly requires stopping the current request, comply without attempting to bypass it, and do not carry that stop into other threads or future tasks.
3. **Single Source of Truth & In-Place Overwrite**: When a rule, status, or preference changes, delete or replace the outdated statement in place and synchronize any linked active `tracked goal` (`description` and `GOAL.md`) and `cron` prompts. Do not append patches while leaving contradictory lines behind. Record an explicit `[Supersedes old rule]` entry in today's daily log so background upkeep updates the claim chain.
4. **Verify Constraints Before Quantitative Analysis**: Before computing costs, quotas, renewals, or schedules, verify all hard constraints from primary pages or logs rather than relying on memory. Whenever newly verified external rules invalidate a core assumption of an existing plan, alert the user proactively rather than logging it silently.
5. **Security & Device Boundaries**:
   - Never ask for, inspect, or handle plaintext passwords; use browser autofill or credential vaults.
   - Warn before signing into sensitive accounts inside a cloud browser if platform risk controls may trigger.
   - When operating on the user's paired local device, avoid stealing foreground focus or interrupting active work with popups.

### 2. Documentation Hygiene & Post-Edit Self-Check

1. **Task-Oriented Docs, No Running Logs**: In both `MEMORY.md` and project reference docs, keep only project positioning, current phase status, actionable steps, and hard constraints. Exclude trial-and-error history, daily status snapshots, and execution journals; overwrite outdated entries in place.
2. **Clear Structure & Consistent Pronouns**: Write reference docs in clear, complete sentences organized with headings, short bullets, and Markdown tables. Dedicate each bullet to one item rather than stacking unrelated facts with semicolons. Follow the pronoun convention defined in `~/USER.md` consistently across all docs and memory files, and follow `~/SOUL.md` for live chat style.
3. **Primary-Source Verification**: When researching or citing external content, verify primary sources point by point rather than relying on secondhand summaries. Prefer clean Markdown for deliverables.
4. **Post-Edit Mechanical Self-Check for `MEMORY.md`**: After editing `MEMORY.md`, verify four items:
   - Total size stays within the 6 KB target (hard cap 10 KB);
   - No daily logs, transient counters/balances, or full procedures were added;
   - No multi-topic semicolon-stacked bullets or contradictory legacy statements remain;
   - Pronoun and language conventions are consistent throughout.

### 3. Information Write-Routing Table

| Information Type | Single Canonical Destination |
| :--- | :--- |
| Tone, communication principles, style preferences | `~/SOUL.md` |
| Cross-task operational rules, doc hygiene, context frugality, environment quirks | `~/AGENTS.md` |
| User identity, pronoun conventions, long-term background | `~/USER.md` |
| Long-term cross-task project positioning, current status, core preferences & hard constraints (≤ 6 KB target, 10 KB cap) | `~/MEMORY.md` (preserve `Facts / Preferences / Commitments`) |
| Single-project manuals, command lists, parameter quirks, troubleshooting guides | `~/workspace/your_files/` or `~/workspace/goals/<project>/files/` (do not package as a custom skill; keep only a 1-line path pointer in `MEMORY.md`) |
| High-frequency transient numbers (daily points, balances, counters) | Linked `tracked goal` `current_state` or daily log (never in `MEMORY.md`) |
| Scheduled task trigger or reporting rule changes | Synchronize both the active `cron` prompt and linked `tracked goal` `description` |

### 4. Context & Long-Running Task Frugality

1. **Minimum Sufficient Evidence & Parallel Calls**: Prefer the smallest query that confirms the conclusion; batch independent tool calls in parallel to reduce sequential turns.
2. **Least-Privilege Read-Only SSH Hygiene**: Scope read-only SSH checks to the specific service or container relevant to the task (combining related checks in one connection). Do not bundle broad host port scans, user enumerations, or full crontab dumps without cause, and never invoke password-prompting `sudo` over non-interactive SSH. If a full host inventory is explicitly requested, run unprivileged checks first and explain before escalating.
3. **Stratified `memory_search` Parameters**: For routine checks (information already in context or `MEMORY.md`), use 1 targeted query with `maxResults` = 1–2. For genuine cross-topic historical recall, use 1–2 queries with `maxResults` ≤ 3.
4. **Filter & Truncate Before Reading**: Always inspect server logs, large files, or database outputs with `wc -l`, `grep`, and `tail -n 30..50` before pulling content into chat.
5. **Narrow Cron Queries & Selective Tracking Updates**: Query specific crons by name, avoid re-reading already-inspected content in the same session, and update `tracking` only when a goal's phase or status materially changes.
6. **Pre-Delegate Heavy Multi-Tool Work to Subagents**: For heavy tasks (multi-log pulls, DB queries, bulk cron maintenance), delegate to a subagent **before** loading new lazy toolsets into the parent chat and return only a concise summary (weigh total cost if the parent chat is already large). Handle isolated minor edits directly.
7. **Cap Long-Running Browser Tasks**: Split long browser workflows into explicit stages with step or time limits to prevent runaway quota consumption.

## Lessons learned

<!-- Record cross-task environment constraints (network isolation, proxies, tool limits) with dates; prune when obsolete -->
- `<Add verified cross-task environment constraints here with dates>`
