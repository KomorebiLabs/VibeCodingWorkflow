---
name: code-review-and-quality
description: Use when reviewing a completed change before merge or delivery for correctness and regression risk.
---

# Code Review and Quality

Review the change against its intended behavior and surrounding contracts. Prioritize defects over style preferences.

## Review Order

1. Read the task, spec, plan, and handoff summary.
2. Inspect the diff and affected callers, consumers, tests, and planned verification.
3. Review five axes: correctness, simplicity, architecture, security, and performance.
4. Report findings by severity, with evidence and a concrete fix direction.

## Finding Format

```text
[阻断 / 高 / 中 / 低] path:line — concise problem
Why it matters: concrete failure scenario
Suggested direction: smallest reasonable fix
```

## Review Rules

- Do not report preferences as defects.
- Do not redesign working code without evidence.
- Do not rubber-stamp; state what was actually reviewed.
- Do not soften a real production risk.
- Quantify impact when possible.
- Check whether the change is proportionate and whether tests/verification match the plan rather than demanding blanket test expansion.

## Workflow Handoff

End with **pass**, **needs-fix**, or **escalate**. List blocking findings first, cross-check the handoff against code, and state what was not reviewed.
