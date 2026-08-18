---
name: code-simplification
description: Use when working code is unnecessarily complex without changing its behavior.
---

# Code Simplification

Make working code easier to understand without broadening scope or changing observable behavior.

## Process

1. Establish current behavior, ownership, and project conventions before touching code. Do not remove a structure whose purpose is unknown.
2. Identify the smallest source of complexity: duplication, indirection, branching, naming, or unnecessary abstraction.
3. Choose the simplest equivalent shape and make one focused change at a time.
4. Re-check behavior using the task's planned verification method.
5. Keep the refactor only if the resulting code is genuinely easier to read and review.

## Signals

Look for deeply nested control flow, long multi-purpose functions, unclear names, premature abstractions, duplicate logic, and feature-specific logic leaking into shared modules.

## Rules

- Preserve public behavior, error semantics, ordering, side effects, and performance unless explicitly changing them.
- Prefer clear names and direct control flow over clever compression.
- Do not introduce a general abstraction for one current use.
- Keep the diff proportional to the readability gain.
- Do not mix unrelated feature work, drive-by formatting, or speculative cleanup.

## Workflow Handoff

State the complexity removed, behavior preserved, files changed, verification evidence, and any simplification deliberately left for later.
