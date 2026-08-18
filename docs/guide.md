# Komorebi Workflow Guide

This is the active repository guide. Historical plugin and host setup material is retained under `docs/archive/plugin-guides/` and is not runtime context.

## Lifecycle

```text
raw idea
  -> spark-catching
  -> set-building
  -> storm-typing
  -> spec-forging
  -> plan-splitting
  -> fire-coding
  -> gate-reviewing
  -> heart-searching
  -> report-writing
  -> milestone-closing
```

The Harness-Agent is active from the first sentence of `spark-catching` and coordinates every stage. `harness-rebooting` always proceeds to `heart-searching` before returning to the earliest stage that can resolve its root cause.

`/spark`, `/spec`, `/plan`, `/build`, and `/parallel-build` are command shortcuts for these stage contracts, not replacements for their Checkpoints.

## Stage Contracts

### `spark-catching`

The Harness-Agent is active immediately. Use `idea-refine`, the personal `grilling` Skill, and the repository `github-research` Skill at `skills/github-research/SKILL.md`. Do not use `source-driven-development` for idea research; it is reserved for authoritative API, SDK, framework, and library documentation decisions later in the workflow.

Produce a landscape brief comparing candidates by problem, architecture, dependencies, activity, license, reusable decisions, and decisions to avoid. Finish with coarse reuse/fork/integrate/build direction, technology direction, system boundaries, MVP, and development order. Do not create files, write code, install dependencies, or begin implementation. Stop at the Research Checkpoint.

### `set-building`

Use `context-engineering` to create or verify concise `CLAUDE.md`, compatible `AGENTS.md`, relevant `rules/`, shared `prompts/`, and the active `docs/` skeleton. The Harness-Agent already exists from `spark-catching`; this stage does not create a new one.

### `storm-typing`

Use `interview-me` for focused 3–5 question batches, `idea-refine` for scope and value, and `doubt-driven-development` to challenge assumptions. Agreement requires goal, users, why now, scope, non-goals, success criteria, and accepted research direction. Stop at the Product Checkpoint.

### `spec-forging`

Use `spec-driven-development` to write the direction specification and a quantified high-level direction plan under `docs/specs/`. Include capability areas and approximate priorities, MVP/deferred scope, architecture boundaries, key interfaces/data flows, milestone order, coarse success measures, constraints, risks, and changeable assumptions. Markdown is authoritative; HTML is optional. Stop at the Direction Plan Checkpoint. The plan is the Harness-Agent's evolving project standard, not an immutable promise and not a detailed task plan.

### `plan-splitting`

Use `planning-and-task-breakdown` to select the next coherent vertical task. Create a qualified plan under `docs/plans/<phase-or-sprint>/<task>/plan.md` containing goal, scope, non-goals, dependencies, files/modules, completion criteria, risks, allowed Skills, and A/B/C verification.

In the same designated task directory create:

- `coding-agent.md` — project-specific opening prompt;
- `review-agent.md` — project-specific opening prompt.

Each prompt must reference the active direction plan and task plan, exact scope, non-goals, allowed Skills, verification boundary, handoff/review output, and safety limits. Stop at the Task Package Checkpoint; do not begin implementation before approval.

Only after this Checkpoint, perform the simple concurrency admission decision. Default to serial. Use `/parallel-build` only when independent tasks have disjoint ownership, stable interfaces, no shared migrations/lockfiles/generated outputs/global mutable state, local verification, and declared cross-task verification.

### `fire-coding`

Open the approved project-specific Coding-Agent prompt. `incremental-implementation` is optional: use it only when the task is multi-file, risky, recoverability-sensitive, or contract-first. Skip it for tiny obvious edits, documentation, configuration, or static content when internal slicing adds no value.

Load only task-triggered Skills. Execute the planned A/B/C verification and return the project-specific handoff. In parallel mode, use one Coding-Agent per Worktree and keep the coordinator checkout read-only; one Integration-Agent integrates accepted branches in a separate Worktree.

### `gate-reviewing`

Open the project-specific Review-Agent prompt in a fresh context. Use `code-review-and-quality` by default; add security, performance, browser, testing, or Persona lenses only when relevant. Review against the direction plan, task plan, changed artifact, verification evidence, and handoff. Stop at the Gate Checkpoint with `pass`, `needs-fix`, or `escalate`. Repair loops are limited to three.

### `heart-searching`

After every completed stage and always after `harness-rebooting`, use `skills/heart-searching/SKILL.md` and `rules/heart-searching.md`. Record observation, cause/evidence, correction target, exact CLAUDE/rules update, and next-stage implication. Promote only concrete reusable corrections; keep one-off chronology in the report. Do not continue until the reflection exit contract is satisfied.

### `report-writing`

Write `docs/reports/<task>-report.md` as the source of truth. Include outcome, affected areas, verification evidence, review decision, difficulties/solutions, reflection, risks, and next recommendation. Generate HTML only when useful for presentation.

### `milestone-closing`

The Harness-Agent performs acceptance against the quantified direction plan, reports, verification evidence, remaining risks, and actual repository state. Present the result to the user. The milestone closes only at the Checkpoint when both the user and Harness-Agent accept it. If either rejects, return to the relevant stage or `harness-rebooting`.

### `harness-rebooting`

Use `context-engineering` and `debugging-and-error-recovery` to classify intent, direction, task size/ownership/verification, context, tool/environment, or implementation failure. Build a fresh compact packet, perform `heart-searching`, and return to the earliest resolving stage. Never begin a fourth blind repair round.

## Skill Library by Role

- **Harness:** `using-agent-skills`, `idea-refine`, personal `grilling`, `github-research`, `interview-me`, `doubt-driven-development`, `spec-driven-development`, `planning-and-task-breakdown`, `context-engineering`, `heart-searching`.
- **Coding:** `test-driven-development`, `api-and-interface-design`, `frontend-ui-engineering`, `browser-testing-with-devtools`, `debugging-and-error-recovery`, `code-simplification`, plus task-specific operational Skills; `incremental-implementation` is optional.
- **Integration:** no additional domain Skill by default; follow `rules/worktrees.md`, accepted handoffs, stable contracts, dependency order, and cross-task verification.
- **Review:** `code-review-and-quality`, `security-and-hardening`, `performance-optimization`, and specialist Personas.
- **Delivery:** `documentation-and-adrs`, `observability-and-instrumentation`, `ci-cd-and-automation`, `deprecation-and-migration`, `git-workflow-and-versioning`, `shipping-and-launch`.

## Document Flow

- `docs/specs/` answers what and why and contains the quantified direction standard.
- `docs/plans/` contains qualified task directories with plan and project-specific Agent prompts.
- `docs/reports/` records what happened, review evidence, reflection, and acceptance.
- `rules/learnings/` contains reusable changes to future Agent behavior.
- `docs/archive/` is inactive history.

No Superpowers Skill or directory is part of this workflow.
