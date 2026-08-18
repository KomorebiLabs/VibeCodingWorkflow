---
name: heart-searching
description: Use after a completed workflow stage or recovery attempt when the Agent must identify concrete mistakes, omissions, wasted context, and reusable corrections.
---

# Heart-searching

Turn experience from the just-finished stage into one concrete improvement to the project's future operating memory. This is a short evidence-based reflection, not a motivational monologue or a duplicate code review.

## Reflection

Inspect the stage output, handoff, review, and actual files. Record:

- **Observation:** what happened, including the exact omission, wrong assumption, wasted action, or near miss;
- **Cause/evidence:** why it happened and which artifact or event supports that diagnosis;
- **Correction target:** what future Agent behavior must change;
- **File update:** the exact `CLAUDE.md` or `rules/<topic>.md`/`rules/learnings/<topic>.md` change;
- **Next implication:** how the correction affects the next stage.

## Promotion Rules

- Put a short global behavior rule in `CLAUDE.md` only when it applies across projects or stages.
- Put a detailed workflow or task-type rule in `rules/`.
- Put a recurring, reusable pitfall in `rules/learnings/` and update its index.
- Keep one-off chronology and unresolved speculation in the current report; do not turn every reflection into a permanent rule.
- Avoid duplicate rules. If the correction is already covered, record why no file change is needed.

## When It Runs

Run after each completed stage task and always after `harness-rebooting`. It runs before the next stage. It does not silently widen scope, rewrite the active specification, or erase failed evidence.

## Workflow Handoff

Return the five reflection fields, the exact file diff or a reason no update was needed, and the next-stage implication. The stage is complete only after the Harness-Agent confirms the memory update is concrete, non-duplicative, and relevant.
