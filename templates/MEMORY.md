# MEMORY.md

> **Maintenance Constraints (Full Specification in `~/AGENTS.md`)**
> Store only long-term, cross-task project positioning, current phase status, core preferences, and hard constraints. Keep total size within 6 KB (hard cap 10 KB).
> Do not write daily logs, transient balances or counters, trial-and-error history, or full operational manuals into this file. Place detailed guides in isolated workspace files and keep only a path pointer here.
> When rules or statuses change, overwrite or delete outdated statements in place and synchronize linked active goal descriptions and cron instructions.
> Preserve the `Facts`, `Preferences`, and `Commitments` sections. Put one item per bullet and avoid stacking unrelated facts in a single bullet.

## Facts

### Shared Environment & Task Division

- **Core Infrastructure & Shared Resources**: `<List servers, account systems, or shared environments used across multiple tasks; store connection details and configs in workspace docs and link paths only>`
- **Division of Labor**: `<Specify which task types Muse handles directly and which high-complexity tasks Muse should only summarize for external tools or manual handling>`

### `<Active Project 1>`

- **Positioning & Current Status**: `<Summarize project goal, current running state, linked scheduled jobs, and designated reporting chat in 1–2 sentences>`
- **Autonomy & Approval Boundary**: `<Specify which routine actions Muse may execute autonomously vs. which high-risk actions require explicit user approval>`
- **Hard Constraints**: `<List standing non-negotiable constraints for this project; exclude one-time temporary pauses>`
- **Reference Doc Pointer**: `<Canonical workspace path for this project's manual, e.g., ~/workspace/goals/<project>/files/<guide>.md, to be read on demand>`

### `<Active Project 2>`

- **Positioning & Current Status**: `<Repeat the same structure for additional active projects; remove completed or long-paused projects from this section>`
- **Hard Constraints & Doc Pointer**: `<List standing constraints and the workspace doc path rather than embedding step-by-step procedures here>`

## Preferences

- **Cross-Task Standing Preferences**: `<List stable preferences that apply across multiple tasks, one per bullet; place project-specific preferences in their respective project docs>`

## Commitments

- `<List only open, cross-session commitments pending fulfillment; delete immediately once fulfilled>`
