# Git Worktree Concurrency

Default to one Coding-Agent. Enable worktree concurrency only for a planned batch of at least two tasks whose writes and contracts are independent.

## Admission Gate

Parallel tasks must share a stable base commit and have:

- no dependency on another task in the same batch;
- disjoint owned files or explicitly stable interfaces;
- no shared migration, lockfile, generated artifact, global config, schema, or mutable external environment;
- task-local A/B/C verification plus declared integration verification.

If independence is uncertain, serialize. Default maximum: three concurrent Coding-Agents.

## Isolation Setup

1. Detect whether the coordinator is already in a linked worktree; do not nest worktrees.
2. Prefer the Harness native worktree tool. Use `git worktree` only when no native isolation tool exists.
3. For manual project-local worktrees, require `.worktrees/` to be ignored.
4. Start every batch from one clean, verified base commit. Uncommitted work must not be copied or silently included.
5. Name branches `komorebi/<batch>/<task>` and paths `.worktrees/<batch>/<task>`. Use a separate `komorebi/<batch>/integration` worktree for integration.
6. Run the task-relevant setup and clean baseline verification in each worktree before editing. A failing baseline blocks that task until the user decides how to proceed.

Invoking or approving `/parallel-build` authorizes reversible worktree and task-branch creation for that batch. It does not authorize push, merge to the target branch, publication, destructive cleanup, or force operations.

## Execution

- One writing Coding-Agent per worktree; the coordinator's checkout stays read-only.
- No Coding-Agent may edit another worktree, change shared Git metadata, integrate branches, or spawn another writing Coding-Agent.
- Each task follows its own plan, verification boundary, review gate, three-round repair limit, and handoff.
- A failed task does not erase successful sibling worktrees.

## Integration Gate

After task reviews pass, one Integration-Agent uses the integration worktree and applies task branches in dependency order. Before each integration, confirm the branch head and handoff. Resolve only mechanical conflicts; semantic conflicts return to planning or the owning task instead of being guessed through.

Run the declared cross-task integration verification. Present the integrated result and evidence to the user before merging it into the target branch, pushing, or publishing.

## Cleanup

Remove only worktrees whose changes are committed, reviewed, integrated, and no longer needed. Verify a clean status first, use the native cleanup mechanism when available, then prune stale metadata. Never force-remove a dirty/unmerged worktree or delete a task branch containing unintegrated work.
