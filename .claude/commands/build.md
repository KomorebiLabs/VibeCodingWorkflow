---
description: Implement the next qualified task within its declared verification boundary, using incremental slicing only when useful
---

Do not automatically invoke `incremental-implementation`; it is optional. Load it only when the task is multi-file, risky, recoverability-sensitive, or contract-first. Skip it for tiny, obvious, documentation, configuration, or static-content work when the plan does not need incremental coordination.

Invoke `test-driven-development` only when the active plan selected focused automated proof for core logic, high-risk behavior, or a regression.

Read the qualified task under `docs/plans/`, its related direction plan, the project-specific Coding-Agent opening prompt, `rules/workflow.md`, `rules/testing.md`, and `rules/heart-searching.md`.

1. Select one user-approved task. Do not implement the entire direction plan in one command.
2. Confirm scope, completion criteria, affected files, risks, allowed Skills, and A/B/C verification level.
3. Work as the only active writing Coding-Agent in the current workspace. For an approved independent batch, route to `/parallel-build` rather than creating ad hoc concurrent writers.
4. Implement the smallest coherent change without expanding scope.
5. Run only the planned verification. If new evidence makes it inadequate, report the mismatch instead of silently adding broad tests.
6. Return the project-specific handoff and enter `heart-searching` before the next stage.

If an unclear failure blocks progress, use `debugging-and-error-recovery`. Irreversible, security-sensitive, credential, permission, destructive-data, deployment, or external-publication actions still require explicit approval.
