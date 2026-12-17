---
name: muse-doctor
description: Diagnose and repair cognitive degradation, memory bloat, rule conflicts, context-window explosion, and safety-refusal leakage in a user's Meta Muse agent from an external coding agent (via browser/Chrome DevTools MCP or user-shared files). Use when a user asks you to inspect, audit, clean up, or optimize their Muse agent.
---

# Muse Doctor (External Coding Agent Diagnostic & Repair Workflow)

Use this skill from an external coding agent (Antigravity, Claude Code, Codex, Cursor, etc.) to audit, restructure, and verify a user's Meta Muse instance experiencing memory bloat, rule conflicts, context explosion, or safety-refusal contamination.

---

## Core Constraints

1. **Read-Only Audit & Checklist First**: Never instruct Muse to modify files, change goals/crons, or run `forget` until the user explicitly approves the cleanup checklist and standing-file drafts.
2. **Session Isolation & Attribution**: Open a **dedicated new side chat** (e.g., `Memory Maintenance`) in Muse rather than operating in a bloated main or project thread. When sending messages on the user's behalf, include the user's requested attribution prefix (e.g., `(Sent by <Agent>)`).
3. **Hard Boundaries**:
   - Never instruct Muse to hand-edit `~/memory/bank/*` or `~/dreams/*`;
   - Never attempt to bypass platform safety blocks or send obfuscated/encoded payloads;
   - Never modify runtime `proactivity.settings` without explicit user consent.
4. **Control Chat Payload**: Keep instructions concise and staged; avoid pasting huge transcripts or repeating full rulebooks in chat, which feeds redundant logs into background `upkeep`.

---

## Five-Phase Workflow

### Phase 1: Read-Only Evidence Collection
In the new side chat (or from user-exported files), collect:
1. **Standing files**: `MEMORY.md`, `AGENTS.md`, `SOUL.md`, `USER.md`, `IDENTITY.md`, `TOOLS.md`, `HEARTBEAT.md`, `PROACTIVE_PREFERENCES.md`.
2. **Derived alignment file**: Read-only snapshot of `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md` to spot stale boundaries, reappearing forgotten topics, or outdated conflicting directives.
3. **Upstream producers**: All `active` `tracked goals` (`description` + `GOAL.md`), all `cron` prompts, `custom-skills`, `memory/people/`, `memory/groups/`, and `memory/shopping/PROFILE.md`.
4. **Context baseline (if bloat/quota is reported)**: `/status` of heavy threads, tool payload sizes, lazy toolset loading patterns, log-reading commands, and long browser tasks.

### Phase 2: Structured User Decision Checklist
Deliver a Markdown decision table listing current `MEMORY.md` items, `active` goals, crons, and anomalous entries:
- Tag recommended action: `Keep in MEMORY` / `Demote to Workspace Doc` / `Soft Delete (zero side effects)` / `Official forget (clears daily logs, claims & derived projections; resets Feed interests)`;
- Highlight promoted temporary pauses and stale inherited directives in `ALIGNMENT_SYNTHESIS.md`.

### Phase 3: Draft Clean Standing Files for Approval
Draft updated standing files with strict separation of concerns:
1. **`AGENTS.md` (strictly cross-task, zero project names)**:
   - Scope boundaries with assistant-side temporary-scope anchoring, one-time safety-refusal isolation, single source of truth & in-place overwrite, constraint-first quantitative verification;
   - Information write-routing table and post-edit `MEMORY.md` mechanical self-check;
   - Seven context-frugality rules (minimum sufficient evidence, least-privilege read-only SSH, stratified `memory_search`, filter/truncate logs, narrow cron queries, pre-delegate heavy multi-tool work to subagents, cap long browser tasks).
2. **`MEMORY.md` (≤ 6 KB target, 10 KB hard cap)**:
   - Visible top-level Markdown blockquote declaring maintenance constraints (not an HTML comment, which `upkeep` easily ignores);
   - Preserve `Facts / Preferences / Commitments`, keeping only 1-line positioning/status, hard constraints, and workspace doc pointers per active project.
3. **`USER.md` & `SOUL.md`**: Keep minimal, defining user context, pronoun conventions, and interaction preferences without conflicting with `AGENTS.md`.

### Phase 4: Supervised Four-Step Rollout
After user approval, guide Muse step by step and verify each stage before advancing:
1. **Step 1 (Clean Upstream Producers)**: Set obsolete `tracked goals` to `completed`, trim retained goal `description`s (≤ 70 chars) and sync `GOAL.md`, update stale `cron` prompts, prune obsolete `custom-skills` / `groups` / `shopping` / `PROACTIVE_PREFERENCES`.
2. **Step 2 (Consolidate Workspace Manuals)**: Merge per-project operational details into one canonical file under `~/workspace/your_files/` or `~/workspace/goals/<project>/files/`, removing duplicate drafts and running logs.
3. **Step 3 (Deploy Standing Files + Superseding Entries)**: Write the standing files and append explicit `[Supersedes old rule]` entries to today's daily log for all reversed rules so `upkeep` establishes `superseded` chains in PostgreSQL.
4. **Step 4 (Batched Narrow `forget`)**: Run two-phase official `forget` consecutively for all user-approved physical removals (private data, safety-refusal leakage, or source daily-log lines behind stale `ALIGNMENT_SYNTHESIS.md` directives).

### Phase 5: Verification & Long-Term Safeguards
1. **Isolate & Verify**:
   - Archive the `Memory Maintenance` side chat and advise the user to archive or `/clear` previously bloated or refusal-tainted threads;
   - Open a clean side chat, run a representative mid-complexity inspection, and verify via `/status` that context growth dropped materially.
2. **Configure Recurring Silent Patrol**:
   - Help set up a 2–3× weekly silent read-only patrol cron comparing against a standing-file baseline, alerting only on bloat, routing violations, leaked temporary stops, or reappearing forgotten topics.
