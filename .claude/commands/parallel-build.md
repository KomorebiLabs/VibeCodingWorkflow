---
description: Build an approved batch of independent tasks concurrently in isolated Git worktrees
---

Use `rules/worktrees.md` and `prompts/parallel-coding-agent.md`. This command authorizes reversible worktree and task-branch creation for the approved batch, but not merging to the target branch, pushing, publishing, force cleanup, or deleting unintegrated branches.

1. Read the active specs and plans. Require at least two ready tasks with a dependency graph, exact ownership, task-local A/B/C verification, and cross-task integration verification.
2. Reject or serialize tasks that share files, changing interfaces, migrations, dependency lockfiles, generated artifacts, global config, schema, or mutable external environments. Default maximum concurrency is three.
3. Detect existing isolation. Prefer the Harness native worktree mechanism; use manual `git worktree` only when none exists. Do not create nested worktrees.
4. Require one clean verified base commit. For manual isolation, verify `.worktrees/` is ignored; create `komorebi/<batch>/<task>` branches and `.worktrees/<batch>/<task>` paths.
5. Run setup and the task-relevant baseline in every worktree. Stop a task whose baseline fails and report it; do not hide the failure behind sibling progress.
6. Dispatch one writing Coding-Agent per worktree. Each task receives only its contract, owned surfaces, verification boundary, and relevant context.
7. Review each task independently. Repair loops remain limited to three.
8. After accepted task branches exist, create `komorebi/<batch>/integration` in a separate worktree and use `prompts/integration-agent.md` to integrate branches sequentially.
9. Run declared integration verification and present the integration result for the user's merge decision.
10. Clean only committed, reviewed, integrated, clean worktrees. Preserve every dirty or unintegrated branch/worktree.
