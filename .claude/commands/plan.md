---
description: Split an active Komorebi direction into a qualified task plan and project-specific Agent opening prompts
---

Invoke `planning-and-task-breakdown` during `plan-splitting`.

Read the accepted quantified direction plan under `docs/specs/`, `rules/workflow.md`, `rules/testing.md`, and only the codebase sections needed to understand dependencies.

1. Select the next coherent vertical task rather than planning the entire imagined future.
2. State goal, in scope, out of scope, dependencies, affected files/modules, completion criteria, risks, and exactly one A/B/C verification level.
3. Record permitted task-specific Skills and choose execution mode: serial by default; an isolated batch only when `rules/worktrees.md` admission conditions are proven, including disjoint ownership and integration verification.
4. Create a qualified plan at `docs/plans/<phase-or-sprint>/<task>.md`.
5. Create project-specific opening prompts in the designated project prompt directory: `coding-agent.md` and `review-agent.md`. They must reference the active spec/plan, scope, non-goals, allowed Skills, verification boundary, handoff, review output, and safety limits.
6. Stop at the Task Package Checkpoint. Do not implement until the user confirms the plan and opening prompts.

Do not create an additional `tasks/todo.md` source of truth.
