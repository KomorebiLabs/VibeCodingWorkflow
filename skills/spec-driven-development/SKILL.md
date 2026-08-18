---
name: spec-driven-development
description: Use when a project, feature, or significant change lacks a stable specification or clear boundaries.
---

# Spec-Driven Development

Convert agreed intent into a compact direction document before implementation. The spec defines what to build, why, constraints, and what is deliberately excluded.

## Spec Contents

- problem, users, and desired outcome
- goals, non-goals, MVP, and deferred scope
- architecture direction and module boundaries
- data/API contracts and important invariants
- technology and integration constraints
- completion criteria, assumptions, and known risks

Do not force every acceptance line to carry a separate verification recipe. Define meaningful verification boundaries later in `planning-and-task-breakdown`.

## Direction Plan Checkpoint

For a substantial project, the spec stage must also produce a quantified high-level direction plan for the Harness-Agent:

- major capability areas and their approximate priority;
- MVP boundary and deferred scope;
- architecture/module boundaries and key interfaces;
- milestone order and dependency shape;
- coarse success measures, constraints, and known risks;
- assumptions that may change later.

Save the authoritative Markdown plan under `docs/specs/` and generate an HTML view only when it improves review. Stop at the direction-plan Checkpoint for user confirmation. This is a living standard for the development process, not an immutable promise.


1. Read the confirmed intent and relevant project context.
2. Write the smallest complete direction spec.
3. Mark assumptions, open decisions, and non-goals explicitly.
4. Check that the spec does not contradict the confirmed intent or project constraints.
5. Hand it to `planning-and-task-breakdown`; do not implement from an unconfirmed or contradictory spec.

## Workflow Handoff

Save the spec in the project's `docs/specs/` convention. Return its path, key decisions, boundaries, open questions, and next planning input.
