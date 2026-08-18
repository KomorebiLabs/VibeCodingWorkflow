# Komorebi Workflow

Komorebi is a long-running multi-Agent workflow for turning an initial software idea into reviewed, documented implementation without wasting context on duplicated policy or excessive testing.

## Start Here

The normal entry point is `spark-catching`, not a pre-existing specification:

1. The Harness-Agent is active from the first sentence and discusses the raw idea with the user.
2. Run `idea-refine`, the personal `grilling` skill, and the repository `github-research` skill before deciding to build from scratch.
3. Continue through the stages in `docs/guide.md`.

Do not create implementation files or output code during `spark-catching`.

## Active Project Structure

```text
CLAUDE.md              concise constitution and index
AGENTS.md              cross-agent compatibility and handoff rules
rules/                 detailed policy loaded only when relevant
prompts/               reusable stage templates; task prompts live with task plans
references/            user-requested deep reference library
skills/                26 compact runtime specialist modules
agents/                optional Review-Agent personas
docs/guide.md          authoritative workflow guide
docs/specs/            project direction and quantified direction plans
docs/plans/            qualified task plans and task-specific Agent prompts
docs/reports/          review plus delivery reports
docs/archive/          inactive or superseded documents
scripts/ and evals/    repository/plugin maintenance only
```

## Stage Index

| Stage | Default skill(s) | Output |
|---|---|---|
| `spark-catching` | Harness-Agent + `idea-refine` + personal `grilling` + `github-research` | idea brief, research brief, and direction Checkpoint |
| `set-building` | `context-engineering` | project instructions and document skeleton |
| `storm-typing` | `interview-me`, `idea-refine`, `doubt-driven-development` | agreed goal, scope, and success criteria |
| `spec-forging` | `spec-driven-development` | quantified direction plan and `docs/specs/` |
| `plan-splitting` | `planning-and-task-breakdown` | qualified task plan, Agent opening prompts, and verification boundary Checkpoint |
| `fire-coding` | task-specific; `incremental-implementation` optional | implementation and handoff |
| `gate-reviewing` | `code-review-and-quality`, optional audit skills/personas | review gate |
| `heart-searching` | Harness reflection; relevant learning/context skills only | updated CLAUDE/rules learning memory |
| `report-writing` | `documentation-and-adrs` when needed | Markdown/HTML report and reusable learning |
| `milestone-closing` | Harness acceptance | user + Harness acceptance Checkpoint |
| `harness-rebooting` | `context-engineering`, `debugging-and-error-recovery` | recovery plan and Heart-searching |

Use `using-agent-skills` only when the correct specialist is genuinely unclear. Use the smallest effective skill set; the table is routing guidance, not an instruction to load every skill.

## Constitution

- **T1 — Handoff:** every Coding-Agent reports work, changed files, verification evidence, remaining risks, and next recommendation.
- **T2 — Bounded repair:** a task may loop from review to fix at most three times; then `harness-rebooting` diagnoses the plan rather than continuing blindly.
- **T3 — Verification boundary:** `plan-splitting` selects automated, manual, or no verification. Do not broaden it merely because a testing skill exists.
- **T4 — Isolated writers:** default to one Coding-Agent. In an approved worktree batch, each worktree has exactly one writing Coding-Agent, the coordinator checkout stays read-only, and one Integration-Agent combines accepted branches sequentially.
- **T5 — Reflection:** after a completed stage or `harness-rebooting`, `heart-searching` records concrete failures, omissions, and reusable corrections in `CLAUDE.md` or a relevant `rules/` learning file.
- Human Checkpoints occur after `spark-catching` research, when `storm-typing` reaches agreement, after the quantified `spec-forging` direction plan, after the qualified `plan-splitting` task package and Agent prompts, at the `gate-reviewing` decision, and at `milestone-closing`. The remaining normal stages are automatic within their approved scope.
- Do not use Superpowers skills or directories in this workflow.
- `grilling` is a personal external Skill slot, not a Komorebi runtime dependency; the repository's `github-research` and `heart-searching` are runtime Skills.

## Rules Index

Read only the rule needed for the current decision:

- `rules/workflow.md` — stage routing, Checkpoints, handoff, three-round limit, single writer.
- `rules/testing.md` — verification levels and anti-over-testing boundary.
- `rules/context.md` — minimum context packets, stopping rules, and context reset.
- `rules/docs.md` — document ownership, naming, reports, and archive policy.
- `rules/worktrees.md` — opt-in isolated concurrency, integration, and safe cleanup.
- `rules/heart-searching.md` — reflection and memory-promotion contract after every stage.
- `rules/learnings/index.md` — reusable lessons distilled from completed reports; load only a relevant topic.
- `skills/github-research/SKILL.md` — idea-stage GitHub landscape research.
- `skills/heart-searching/SKILL.md` — evidence-based stage reflection.

## Commands

- `/spark` — raw idea and GitHub landscape research
- `/parallel-build` — approved independent tasks in isolated worktrees
- `/spec`, `/plan`, `/build`, `/test`, `/review`, `/code-simplify`, `/webperf`, `/ship`

## Runtime and Maintenance Boundaries

- `references/` is explicitly user-directed. Never read or apply it automatically.
- `scripts/` and `evals/` maintain the plugin; they are not runtime prompt content.
- Skills retain their compact methods and handoff contracts. Do not restore a repeated upstream template in every `SKILL.md`.
- Preserve plugin compatibility across manifests and command variants when packaging metadata changes.
