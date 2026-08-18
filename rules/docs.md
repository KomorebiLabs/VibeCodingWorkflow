# Documentation Rules

Documents are project state, but only active documents should guide current work.

## Active Structure

```text
docs/
├── guide.md
├── specs/
├── plans/
│   └── <phase-or-sprint>/
├── reports/
└── archive/
```

- `guide.md` explains the workflow and where active documents belong.
- `specs/` contains project-level goals, boundaries, architecture, and the quantified direction plan that the Harness-Agent follows as an evolving standard.
- `plans/` contains qualified task-level execution contracts and the project-specific Coding-Agent and Review-Agent opening prompts for that task.
- `reports/` combines implementation summary, verification evidence, Review-Agent findings, user gate decision, reflection, and next recommendation. One Markdown file is the source of truth; HTML is an optional presentation generated from it.
- `archive/` contains superseded, inactive, or imported documents. Agents do not load it by default.

Do not create a second `docs/README.md`; use `docs/guide.md`. Do not create active `docs/learning/`, `docs/reviews/`, or `docs/superpowers/` trees.

## Naming

Use descriptive kebab-case names:

- `docs/specs/<project-or-capability>.md`
- `docs/plans/<phase-or-sprint>/<task>.md`
- `docs/reports/<task>-report.md`
- `docs/reports/<task>-report.html`

## Learning Promotion

Raw reflection remains in the task report. Promote a lesson to `rules/learnings/<topic>.md` only when it is reusable, specific, and changes future behavior. Add a short link to `rules/learnings/index.md`. Do not promote one-off chronology or generic advice.

## Currency and Archival

When a document is superseded, move it under `docs/archive/` and state what replaced it. Do not keep two active documents that both claim authority over the same scope. Update the active plan and report at handoff so the next Agent does not have to infer project state from chat history.
