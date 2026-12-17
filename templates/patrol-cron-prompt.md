# Recurring Silent Memory Patrol Cron Prompt Template

Send the prompt below to Muse to create a recurring read-only patrol cron (recommended frequency: 2–3 times per week, e.g., Mon/Wed/Fri at 21:00). Frequent silent checks surface drift within 48 hours while original context is still fresh.

---

## Prompt

```text
Please create a permanent silent patrol cron (running every Monday, Wednesday, and Friday at 21:00 local time) to monitor long-term memory and standing configuration files for bloat, rule conflicts, or routing violations.

Requirements:
1. On initial setup, save a baseline snapshot (file sizes, hashes of standing files, and today's daily-log line count) in a hidden state directory. On each subsequent run, inspect only additions and changes since the baseline.
2. Audit scope:
   - Standing root files (MEMORY.md, AGENTS.md, SOUL.md, USER.md, PROACTIVE_PREFERENCES.md, etc.);
   - ~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md;
   - ~/memory/people/, ~/memory/groups/, ~/memory/shopping/, and the last two days of daily logs;
   - Any newly created long-term memory files or stale active tracked goals.
3. Evaluation criteria (strictly aligned with ~/AGENTS.md):
   - Write routing compliance (ensure single-project manuals are not creeping into MEMORY.md);
   - MEMORY.md size within 6 KB target (10 KB hard cap), with no daily logs, transient counters, or multi-topic semicolon-stacked bullets;
   - Rule updates overwrite outdated statements in place and stay synchronized with active goals and cron prompts;
   - No one-time temporary pauses or platform safety refusals promoted into standing rules;
   - Consistent pronoun and language conventions;
   - No reappearance of previously cleaned or forgotten topics in memory or ALIGNMENT_SYNTHESIS.md.
4. Execution discipline:
   - Strictly read-only; never modify any files automatically;
   - Stay completely silent if everything is compliant;
   - Report only when violations or anomalous additions are detected, listing exact locations, causes, and suggested fixes for my confirmation.
```
