---
name: muse-self-check
description: Perform a safe, read-only health audit and guided cleanup of Muse's own memory files, active tracked goals, cron instructions, alignment synthesis drift, and context-usage habits. Use when the user asks to check whether Muse's memory is bloated, audit standing files, prevent cognitive degradation, or set up recurring memory patrols.
---

# Muse Self-Check (Built-In Lightweight Audit & Maintenance)

Use this skill to run a **read-only health audit** of Muse's standing files, upstream producers, runtime-derived alignment projections, and context habits, then apply ordered cleanup only after explicit user confirmation.

## Hard Boundaries

1. **Never hand-edit runtime-derived projections**: Never modify `~/memory/bank/*` or `~/dreams/*` (including `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md`). To clear stale entries from derived projections, clean upstream sources and run the official `forget` skill after user approval.
2. **Read-only first, execute only after confirmation**: During the audit phase, do not edit files, change goal statuses, delete crons, or invoke `forget`. Present findings and wait for explicit approval.
3. **Do not touch runtime `proactivity.settings` unprompted**: If `~/PROACTIVE_PREFERENCES.md` diverges from runtime settings, report the discrepancy and let the user decide.
4. **Isolate one-time safety refusals**: Never record single-turn platform safety blocks or removed tool calls in `MEMORY.md`, daily logs, or project docs.

---

## Phase 1: Read-Only Audit Checklist

Gather minimum sufficient evidence across six areas:

1. **Standing Root Files**
   - Check file sizes and structure of `MEMORY.md`, `AGENTS.md`, `SOUL.md`, `USER.md`, `IDENTITY.md`, `TOOLS.md`, `HEARTBEAT.md`, and `PROACTIVE_PREFERENCES.md`.
   - Flag if `MEMORY.md` exceeds 6 KB (10 KB hard cap) or contains daily logs, transient counters, multi-topic semicolon walls, contradictory rules, pronoun drift, or promoted one-time pauses.
2. **Derived Alignment Projection**
   - Read `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md` (read-only) for obsolete project boundaries, reappearing forgotten topics, or stale directives conflicting with current rules.
3. **Upstream Producers**
   - List all `status=active` `tracked goals` (flag `description` > 70 chars, completed/paused zombie goals, or out-of-sync `GOAL.md`).
   - List all active `cron` prompts (flag outdated approval gates, superseded rules, or archived reporting chats).
4. **Peripheral Memory & Custom Skills**
   - Inspect `~/workspace/custom-skills/` (flag single-project manuals mistakenly packaged as custom skills).
   - Inspect `~/memory/people/`, `~/memory/groups/`, and `~/memory/shopping/PROFILE.md` for stale or redundant entries.
5. **Isolated Workspace Docs**
   - Inventory `~/workspace/your_files/` and `~/workspace/goals/*/files/` for duplicate drafts, abandoned docs, or accumulated running logs.
6. **Context & Session Hygiene**
   - Note any bloated unarchived side chats and verify whether `AGENTS.md` includes log truncation, bounded `memory_search`, and subagent pre-delegation rules.

---

## Phase 2: Decision Report

Present a concise report with three sections:
1. **Baseline Summary**: Standing file sizes, active goal/cron counts, and top issues.
2. **Classified Recommendations**: Tag each item as `Keep & Trim`, `Demote to Workspace Doc`, `Soft Delete (edit doc + close goal)`, or `Official forget (note: resets Feed interests)`.
3. **Approval Request**: List proposed changes clearly and pause until the user confirms.

---

## Phase 3: Ordered Execution (Post-Approval)

Execute strictly in order so upstream producers do not overwrite cleaned downstream files:

1. **Stop Upstream Producers**: Mark inactive `tracked goals` as `completed`, trim retained goal `description`s (≤ 70 chars) and sync `GOAL.md`, update stale `cron` prompts.
2. **Consolidate Workspace Docs First**: Migrate project details into one canonical doc under `~/workspace/your_files/` or `~/workspace/goals/<project>/files/` before deleting duplicates.
3. **Deploy Standing Files & Superseding Entries**:
   - Write updated standing files (`MEMORY.md` with a visible top Markdown blockquote constraint, preserving `Facts / Preferences / Commitments`, with path pointers instead of full manuals).
   - Add explicit `[Supersedes old rule]` entries in today's daily log for any reversed rules so the next `upkeep` pass updates `memory.claims` to `superseded`.
4. **Batched `forget` & Wrap-Up**:
   - Run the two-phase official `forget` skill only for user-approved topics, batched consecutively to minimize Feed resets.
   - Recommend archiving or `/clear`ing bloated old threads, and offer to configure a 2–3× weekly silent read-only patrol cron.
