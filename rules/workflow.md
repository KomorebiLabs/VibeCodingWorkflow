# Workflow Rules

## Normal Route

```text
spark-catching -> set-building -> storm-typing -> spec-forging
-> plan-splitting -> fire-coding -> gate-reviewing -> heart-searching
-> report-writing -> milestone-closing
```

The Harness-Agent is active from the first sentence of `spark-catching` and remains the coordinator throughout. `harness-rebooting` is an exception route; it always proceeds to `heart-searching` before returning to the earliest stage that can resolve the cause.

## Human Checkpoints

Stop for the user at these decision boundaries:

1. **Research direction:** after `spark-catching` has used `idea-refine`, personal `grilling`, and `github-research` to present the landscape and proposed direction.
2. **Product agreement:** after `storm-typing` has a proposed goal, scope, non-goals, and success criteria.
3. **Direction plan:** after `spec-forging` produces a quantified high-level plan in Markdown or HTML for the Harness-Agent to use as the evolving project standard.
4. **Task package:** after `plan-splitting` produces a qualified plan file plus project-specific Coding-Agent and Review-Agent opening prompts in their designated directory.
5. **Review gate:** after `gate-reviewing` reports `pass`, `needs-fix`, or `escalate`.
6. **Milestone acceptance:** after `milestone-closing`, both the user and Harness-Agent independently accept the milestone.

Within an approved task, specification, planning, implementation, reflection, reporting, and bounded repairs proceed automatically. Irreversible, security-sensitive, credential, permission, or external publication actions still require explicit approval.

## Stage Skills

| Stage | Default | Add only when triggered |
|---|---|---|
| `spark-catching` | Harness-Agent + `idea-refine` + personal `grilling` + `github-research` | none by default |
| `set-building` | `context-engineering` | `documentation-and-adrs` for an existing architecture baseline |
| `storm-typing` | `interview-me`, `idea-refine`, `doubt-driven-development` | domain-specific skill needed to test feasibility |
| `spec-forging` | `spec-driven-development` | `api-and-interface-design`, `frontend-ui-engineering`, `security-and-hardening`, `performance-optimization` |
| `plan-splitting` | `planning-and-task-breakdown` | `deprecation-and-migration`, `ci-cd-and-automation`, `observability-and-instrumentation` |
| `fire-coding` | no mandatory implementation Skill | `incremental-implementation`, `test-driven-development`, source, UI, API, browser, debug, or simplification skills |
| `gate-reviewing` | `code-review-and-quality` | security, performance, browser, testing, or specialist personas |
| `heart-searching` | Harness reflection | relevant context, doubt, or domain skill only when needed |
| `report-writing` | no mandatory skill | `documentation-and-adrs` for durable architectural decisions |
| `milestone-closing` | Harness acceptance | `shipping-and-launch`, `git-workflow-and-versioning`, or operations skills |
| `harness-rebooting` | `context-engineering`, `debugging-and-error-recovery` | `doubt-driven-development`, then `heart-searching` |

`using-agent-skills` is a routing aid when the correct specialist is unclear; it is not a mandatory stage ceremony.

## Heart-searching

After every completed stage, and always after `harness-rebooting`, enter `heart-searching`. Record the concrete failure, omission, wasted context, cause/evidence, and reusable correction. Promote the correction to `CLAUDE.md`, a relevant `rules/<topic>.md`, or `rules/learnings/` only when it changes future behavior; keep one-off chronology in the report. Use `rules/heart-searching.md` and do not continue until the reflection exit contract is satisfied.

## Handoff and Isolated Writers

Default mode uses one Coding-Agent. An approved `/parallel-build` batch may run multiple Coding-Agents only when each has a separate Git worktree and branch under `rules/worktrees.md`. Each worktree still has one writer, the coordinator checkout remains read-only, and one Integration-Agent combines accepted branches sequentially.

A Coding-Agent may delegate read-only or non-conflicting research, but remains responsible for its own worktree and final handoff.

Every implementation or fix attempt ends with `prompts/handoff.md`. A missing handoff means the task is not ready for review.

## Three-Round Repair Limit

Each `needs-fix` decision increments the task's repair counter. A maximum of three Coding-Agent repair attempts is allowed. If the third repaired result still does not pass, stop local patching and enter `harness-rebooting` to determine whether the failure belongs to intent, specification, task size, context, tooling, or implementation.
