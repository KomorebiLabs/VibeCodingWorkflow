---
name: shipping-and-launch
description: Use when preparing a feature or system for production release, rollout, monitoring, or rollback.
---

# Shipping and Launch

A launch is complete only when the change can be released, observed, and recovered.

## Readiness

- intended behavior, non-goals, owner, and limitations are documented
- planned verification passed and critical failures have owners
- security, dependencies, configuration, and migrations are reviewed
- monitoring signals and operational dependencies are ready
- rollout order, feature flags, artifacts, and environment inputs are known
- rollback or forward-fix conditions and recovery path are explicit
- release notes, support notes, and follow-up tasks are prepared

## Process

1. Review readiness against the actual target environment.
2. Choose full, staged, canary, or feature-flagged rollout according to risk.
3. Define success signals, owner, and observation window.
4. Release and observe; continue, pause, rollback, or fix forward based on evidence.
5. Record outcome and remaining work in the report.

## Rollout Rules

Every feature flag needs an owner and removal condition. Do not leave temporary flags or migrations without cleanup and recovery plans.

## Workflow Handoff

Return launch readiness, rollout steps, monitoring signals, rollback trigger, owner, and unresolved risk.
