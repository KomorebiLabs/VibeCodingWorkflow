---
name: observability-and-instrumentation
description: Use when production behavior must become visible through logs, metrics, traces, or alerts.
---

# Observability and Instrumentation

Instrument to answer a concrete operational question, not to collect noise.

## Process

1. Define what “working” and “failed” mean for the feature.
2. Map each question to the smallest useful signal: log, metric, trace, or alert.
3. Add structured fields that support correlation and diagnosis.
4. Set thresholds, ownership, and alert action for signals that need response.
5. Consider volume, cost, latency, privacy, and secret redaction.
6. Verify the signal appears on success and failure paths.

## Signal Choices

- **Logs**: event details and local diagnosis; use stable event names and machine-readable fields.
- **Metrics**: rates, counts, latency, saturation, and trends.
- **Traces**: request paths and cross-service timing.
- **Alerts**: actionable conditions with an owner and runbook.

Use logs for **why**, metrics for **whether/how much**, and traces for **where**.

## Workflow Handoff

Provide operational questions, signals and fields, dashboard/alert destination, retention or privacy notes, and verification evidence. Use `debugging-and-error-recovery` for an active failure.
