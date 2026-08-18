---
name: doubt-driven-development
description: Use when a high-stakes or unfamiliar decision needs a bounded fresh-context adversarial review.
---

# Doubt-Driven Development

Use a fresh perspective to challenge a confident decision. This is a bounded review, not an infinite delegation loop.

## When to Use

Use when a decision changes branching logic, crosses a module/service boundary, depends on invisible invariants, or has an irreversible blast radius such as production deployment, data migration, or public API change.

## Process

1. **CLAIM**: state the decision or invariant being considered in two or three lines.
2. **EXTRACT**: give the reviewer the smallest artifact and its contract—not the full journey or your conclusion.
3. **DOUBT**: ask a fresh-context reviewer for issues only: counterexamples, missing assumptions, boundary failures, and contract violations.
4. **RECONCILE**: inspect each finding against the artifact. Classify it as contract misread, actionable issue, accepted trade-off, or noise; change the artifact when warranted.
5. **STOP**: end when findings are trivial/repeated or after three cycles. Escalate unresolved substantive findings instead of starting a fourth cycle.

## Reviewer Input

Pass **artifact + contract**, not the CLAIM. The reviewer must independently decide whether the artifact satisfies the contract. A role persona may be used, but this adversarial output shape takes precedence over its normal balanced-review format. Offer cross-model review when stakes justify it; do not silently add it to routine work.

## Workflow Handoff

Return the claim, review scope, findings with evidence, resolutions, accepted trade-offs, residual risk, and final confidence or escalation decision.
