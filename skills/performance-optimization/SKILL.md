---
name: performance-optimization
description: Use when a performance requirement or regression points to a frontend, backend, query, database, or runtime bottleneck.
---

# Performance Optimization

Measure first, change the bottleneck, and keep the change only when comparable evidence improves.

## Workflow

1. Define the user-facing or system metric and acceptable target.
2. Capture a representative baseline with workload, environment, and measurement method.
3. Profile or inspect to identify the dominant bottleneck.
4. Apply the smallest targeted fix; do not optimize unrelated code.
5. Re-measure the same scenario and compare before/after.
6. Keep, revise, or revert based on evidence; record trade-offs.

## Common Directions

Check unnecessary network/rendering work, unbounded data, N+1 queries, blocking I/O, poor caching, excessive allocation, and avoidable serialization. Choose the direction from the profile, not from a generic checklist.

## Rules

- Do not claim improvement without a comparable baseline.
- Use the same workload and conditions; account for cache state and measurement noise.
- Change one meaningful variable at a time when attribution matters.
- Do not trade correctness, accessibility, security, or maintainability for an unimportant metric.

## Workflow Handoff

Report metric, baseline, bottleneck evidence, change, after-measurement, trade-offs, and remaining limitation.
