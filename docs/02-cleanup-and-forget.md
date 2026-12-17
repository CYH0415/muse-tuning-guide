# 02 | Memory Audit, Restructuring & Forget SOP

Standard four-step operating procedure for resolving `MEMORY.md` bloat, contradictory rules, and stale state persistence. Always follow three invariants: **read-only audit first, stop upstream producers before rewriting downstream files, and never hand-edit derived projections**.

---

## Prerequisites

1. Create a dedicated new side chat (e.g., `Memory Maintenance`) for this procedure rather than operating inside a bloated main or project thread.
2. Hard boundary: Never hand-edit `~/memory/bank/*` or `~/dreams/*`.

---

## Phase 0: Read-Only Audit & Decision Checklist

Before modifying any file or state, collect a read-only baseline:

1. **Standing files & alignment projection**: Record sizes and contents of `MEMORY.md`, `AGENTS.md`, `SOUL.md`, `USER.md`, `IDENTITY.md`, `TOOLS.md`, `HEARTBEAT.md`, `PROACTIVE_PREFERENCES.md`, and `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md`.
2. **Upstream producers**: List all `status=active` `tracked goals` (with `description` and `GOAL.md`), all enabled/disabled `cron` jobs, `~/workspace/custom-skills/`, `~/memory/people/`, `~/memory/groups/`, and `~/memory/shopping/PROFILE.md`.
3. **Decision classification**: Classify every audited item into one of four actions:
   - **Keep**: Long-term cross-task positioning, status, or hard constraints → retain in `MEMORY.md`.
   - **Demote to workspace**: Single-project procedures, command parameters, and troubleshooting steps → move to `~/workspace/goals/<project>/files/` or `~/workspace/your_files/`.
   - **Soft delete**: Obsolete non-sensitive items → remove from `MEMORY.md` and close the corresponding `goal`.
   - **Official `forget`**: Recurring conflicting rules, sensitive/private data, stale inherited directives in `ALIGNMENT_SYNTHESIS.md`, or safety-refusal records.

---

## Step 1: Clean Upstream Producers & Runtime State

1. **Close inactive `tracked goals`**
   - Set completed, paused, or low-value goals to `completed` (non-destructive and reopenable; immediately exits per-turn injection).
2. **Refresh retained `active` goals**
   - Trim each retained goal's `description` to **≤ 70 characters** reflecting current reality and core constraints; synchronize its `GOAL.md`.
3. **Audit and update `cron` instructions**
   - Delete obsolete crons.
   - Review every active cron prompt and remove superseded preconditions (e.g., outdated approval gates or archived notification channels).
4. **Prune peripheral files**
   - Remove unused `custom-skills`, obsolete `memory/shopping/PROFILE.md` lines, and outdated `people/` or `groups/` pages.
   - Remove self-contradictory lines from `PROACTIVE_PREFERENCES.md` (leave runtime `proactivity.settings` untouched unless explicitly reconfiguring it).

---

## Step 2: Consolidate Isolated Workspace Docs (Migrate Before Deleting)

1. Inventory all existing documents under `~/workspace/your_files/` and `~/workspace/goals/*/files/`.
2. Consolidate each active project into **one canonical reference document**:
   - Move operational details, parameter quirks, and troubleshooting procedures out of `MEMORY.md` into the canonical doc.
   - Keep only task-oriented current procedures and hard constraints; strip historical trial-and-error logs and dated journals.
   - Remove duplicate drafts and abandoned project files (paused project docs may stay in workspace at zero global context cost).

---

## Step 3: Deploy Standing Files & Write Explicit Superseding Entries

1. Write updated `USER.md`, `SOUL.md`, `AGENTS.md`, and `MEMORY.md` using the neutral skeletons in [`templates/`](../templates/):
   - Preserve the `Facts / Preferences / Commitments` structure in `MEMORY.md`, place a visible Markdown blockquote constraint at the top, keep total size **≤ 6 KB (hard cap 10 KB)**, and reference project docs by path pointer only.
2. **Explicitly trigger PostgreSQL superseding chains**:
   - For every rule that reverses a previous rule, record an explicit superseding entry in today's daily log (`~/memory/YYYY-MM-DD.md`):
     ```markdown
     - [Supersedes old rule] Routine service restarts for <Project> are handled autonomously without prior approval (supersedes the earlier one-time pause instruction).
     ```
   - On the next hourly `upkeep` pass, this encourages `memory.claims` to mark the older claim as `superseded` so it stops resurfacing via retrieval.

---

## Step 4: Targeted `forget` & Session Hygiene

### Soft Delete vs. Official `forget`

| Method | Best Used For | Scope | Side Effects |
| :--- | :--- | :--- | :--- |
| **Soft delete** | Finished projects, obsolete non-conflicting notes | `MEMORY.md`, `tracked goals`, `cron` | None |
| **Official `forget` skill** | Stubborn recurring rule conflicts, sensitive data, stale directives in `ALIGNMENT_SYNTHESIS.md`, safety-refusal leakage | Upstream daily-log lines, associated workspace files, derived projections, PostgreSQL `claims`, and vector index | **Resets Feed interests learned from email/calendar on every run** |

**Execution notes**:
- `forget` is two-phase: review the read-only planner output (affected files, claim counts, cleanup plan) before confirming execution.
- Batch all topics requiring `forget` into one consecutive run to avoid resetting Feed interests multiple times.
- To remove stale inherited directives from `ALIGNMENT_SYNTHESIS.md`, trace their source lines in historical daily logs and `memory.claims` first, then run a narrow `forget` against those specific entries.

### Post-Cleanup Wrap-Up
1. **Archive or `/clear` bloated old side chats**: Active bloated threads remain readable by background extraction. Archive the `Memory Maintenance` side chat once done.
2. **Avoid repeating full rules in chat**: Pasting entire standing files back and forth causes `upkeep` to copy them redundantly into daily logs.
3. **48-hour verification**: After 2–3 hourly `upkeep` runs and 1–2 nightly `Dreaming` cycles, verify that `MEMORY.md` remains under 6 KB, `ALIGNMENT_SYNTHESIS.md` stays clean, and new daily entries follow routing rules.
