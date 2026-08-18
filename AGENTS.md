# Komorebi Cross-Agent Instructions

Read and follow `CLAUDE.md` first. This file adapts the same workflow for hosts that discover `AGENTS.md`; it does not duplicate the detailed rules.

## Roles

- **Harness-Agent:** active from the first sentence; owns idea discussion, stage routing, documents, task scope, verification level, acceptance, and recovery.
- **Coding-Agent:** implements one approved task and is the only writing Agent active at that time.
- **Review-Agent:** receives the task contract and implementation evidence in a fresh context, then returns a gate decision.

Skills are prompt modules inserted into these roles. Use the stage map in `CLAUDE.md` and the complete map in `docs/guide.md`. Load the smallest set that changes how the current work should be done.

## Required Operating Rules

- New product work begins at `spark-catching`: the Harness-Agent discusses the idea immediately, then use `idea-refine`, the personal `grilling` skill, and repository `github-research`. Do not code during this stage.
- Before relevant work, load only the matching file from `rules/`; do not ingest the entire repository.
- `plan-splitting` fixes the verification boundary. Small, visual, documentation, configuration, and static-content tasks do not automatically require tests.
- Default to one Coding-Agent. When `/parallel-build` is explicitly approved, use `rules/worktrees.md`: one writing Coding-Agent per isolated worktree, a read-only coordinator checkout, and one Integration-Agent that combines accepted branches sequentially.
- Every Coding-Agent returns the handoff shape in `prompts/handoff.md`.
- After every completed stage and after `harness-rebooting`, enter `heart-searching`: record concrete failure, omission, or reusable correction in the relevant report, `CLAUDE.md`, or `rules/learnings/` before continuing.
- Review/fix is limited to three rounds. After that, route to `harness-rebooting` and then `heart-searching`.
- `milestone-closing` requires both user acceptance and Harness-Agent acceptance before the milestone can close.
- `references/` remains user-requested and opt-in.
- Do not use or reintroduce Superpowers skills, paths, prompts, or workflow dependencies.

## Documents

- `docs/guide.md` is the active workflow guide.
- `docs/specs/` holds project-level direction and quantified direction plans.
- `docs/plans/` holds qualified task plans and project-specific Agent opening prompts.
- `docs/reports/` combines review evidence, delivery summary, and task reflection.
- `docs/archive/` holds inactive documents and must not be loaded by default.
- `rules/worktrees.md` applies only to an approved isolated-concurrency batch; ordinary work remains serial.
- Reusable lessons are distilled from reports into `rules/learnings/`; raw task narratives stay in reports.

## Repository Maintenance

The 25 runtime skills live under `skills/`; personas live under `agents/`. `scripts/`, `evals/`, hooks, manifests, and cross-host commands are maintenance surfaces, not automatic runtime context. Run the relevant validator after changing those surfaces.
