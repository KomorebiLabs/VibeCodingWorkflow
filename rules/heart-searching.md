# Heart-searching Rules

`heart-searching` is a short reflective stage after every completed stage and after `harness-rebooting`. It is not a motivational monologue and it is not a second code review.

## Reflection Questions

Record concrete answers:

- What did the Agent assume that was wrong, weak, or unverified?
- What requirement, boundary, risk, or user preference was nearly missed?
- Which tool call, file read, test, or decision wasted context or time?
- What failed, why did it fail, and what evidence supports the diagnosis?
- What reusable correction should change future Agent behavior?

## Promotion Rule

Keep one-off chronology in the current report. Promote only a reusable correction:

- short global behavior rule → `CLAUDE.md`;
- detailed task-type rule → `rules/<topic>.md`;
- recurring pitfall or lesson → `rules/learnings/<topic>.md` and update its index.

Do not rewrite rules merely to make the reflection look productive. The Harness-Agent checks that each promoted rule is concrete, non-duplicative, and relevant before the user-facing checkpoint.

## Exit Contract

Return: `observation`, `cause/evidence`, `correction target`, `exact file update`, and `next-stage implication`. The stage is complete when the relevant memory/rule update is either made or explicitly judged unnecessary with a reason.
