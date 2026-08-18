---
name: planning-and-task-breakdown
description: Use when clear requirements need to become implementable tasks, dependencies, priorities, and a near-term plan.
---

# Planning and Task Breakdown

Turn a direction into the next useful work, not an imaginary complete roadmap.

## Process

1. Read the spec, non-goals, architecture constraints, and current repository state.
2. Identify dependencies, risks, ownership, and the smallest useful slices.
3. Split the near-term iteration into tasks with one clear outcome each.
4. Order tasks by dependency and risk; select the next task to execute.
5. For each selected task, define scope, files, completion criteria, and a verification type: automated, manual, or none.
6. Prepare the task-specific Coding-Agent prompt and handoff requirements.

## Task Shape

```markdown
### Task N: <outcome>
- Goal:
- In scope:
- Out of scope:
- Dependencies:
- Files or modules:
- Completion criteria:
- Verification: automated | manual | none — <brief boundary>
- Risks:
```

## Sizing and Ordering

Prefer one focused session and one coherent outcome. Break a task when it crosses unrelated concerns, has unclear ownership, or becomes difficult to review. Build foundations before dependents, surface high-risk unknowns early, and plan distant work only as milestones.

Default to one Coding-Agent. A parallel batch is allowed only when at least two ready tasks have no dependency edge, disjoint write ownership or stable interfaces, task-local verification, and declared integration verification. In that case, route to the project's worktree protocol: one writing Agent per isolated worktree and one Integration-Agent applying accepted branches sequentially. If independence is uncertain, serialize.

## Task Package Checkpoint

Before `fire-coding`, produce and confirm a qualified plan file plus project-specific opening prompts:

- `docs/plans/<phase-or-sprint>/<task>.md` — the concrete task contract and verification boundary;
- `<designated prompt directory>/coding-agent.md` — the project's task-opening Coding-Agent prompt;
- `<designated prompt directory>/review-agent.md` — the project's task-opening Review-Agent prompt.

The prompts must name the active spec/plan, scope, non-goals, allowed Skills, A/B/C verification, handoff shape, review output, and safety boundaries. Stop for the user at this Task Package Checkpoint. Do not use a generic prompt merely because one exists at the repository root.


- Do not hide architectural decisions inside task wording.
- Do not force automated tests for trivial, visual, configuration, or documentation tasks.
- Do not let the plan grow stale: update the active task and record deferred work separately.
- Do not enter `fire-coding` until the Task Package Checkpoint is approved.

## Workflow Handoff

Save the near-term plan under the project's `docs/plans/` convention. Return the ordered tasks, selected next task or approved independent batch, dependencies, ownership boundaries, verification decision, and integration verification when parallel.
