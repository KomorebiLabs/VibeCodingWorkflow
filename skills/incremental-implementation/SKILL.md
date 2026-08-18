---
name: incremental-implementation
description: Use when a change spans multiple files or is large enough that one unverified edit is risky; skip it for tiny or obvious work.
---

# Incremental Implementation

This is an optional fire-coding method, not a mandatory workflow stage. Use it when small slices improve risk control, recoverability, contract stability, or reviewability.

## Use It When

- the task spans multiple files or layers;
- an uncertain integration could invalidate the plan;
- a vertical slice, contract-first slice, or risk-first slice reduces meaningful risk;
- the change needs recoverable checkpoints inside one task.

Skip it for tiny obvious edits, documentation, configuration, static content, or another task whose plan does not benefit from internal slicing.

## Process

1. Read the qualified task boundary, contract, and existing implementation.
2. Choose the smallest vertical, contract-first, or risk-first slice that proves useful behavior.
3. Implement only that slice and necessary support.
4. Apply the verification method selected in the plan.
5. Record the slice result before starting another.
6. Stop when the task's MVP and completion criteria are satisfied.

## Rules

- Ask for the simplest working shape before adding abstractions.
- Touch only what the task requires; record adjacent improvements instead of doing them.
- Do not create tests or abstractions beyond the planned risk boundary.
- Do not report a completed slice before its planned verification.

## Workflow Handoff

List completed slices, files changed, verification evidence, remaining risk or deferred work, and the next handoff.
