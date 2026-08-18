---
name: context-engineering
description: Use when starting a substantial session, switching tasks, or when context quality degrades.
---

# Context Engineering

Give the Agent the smallest reliable context needed for the current task. Context is a designed input, not a pile of files.

## Context Packet

Build a short packet containing the objective, non-goals, relevant spec/plan/handoff, files in scope, constraints, known risks, required verification, and expected output.

## Loading Order

1. Read project `CLAUDE.md` or `AGENTS.md`.
2. Read only rules relevant to this task.
3. Read the current plan and smallest relevant source slice.
4. Trace callers or consumers only when the contract requires it.
5. Stop when the next file will not change the decision.

## When Quality Drops

Pause instead of adding more history. Summarize current state, discard stale or duplicate context, restate the task boundary, and reload only missing evidence. Feed specific errors back, not entire logs. Never read the whole repository by default.

## Workflow Handoff

Return what was loaded, what is authoritative, what remains unknown, and the next action. Update rules only when a durable context problem was discovered.
