---
name: api-and-interface-design
description: Use when designing or changing public APIs, module boundaries, or contracts between components.
---

# API and Interface Design

Design interfaces as durable contracts. Keep the public surface small, explicit, and safe to evolve.

## Core Method

1. **Define the contract first**: inputs, outputs, errors, side effects, ownership, and compatibility expectations.
2. **Validate at boundaries**: reject malformed input at the edge; do not make every caller defend against the same invalid shape.
3. **Use stable error semantics**: predictable status, error code, message shape, and retry meaning.
4. **Prefer additive evolution**: add optional fields or new endpoints before breaking existing consumers.
5. **Check consumers**: inspect callers, schemas, generated clients, tests, and documentation before changing a public shape.

## Non-Negotiables

- Do not expose internal data structures as accidental public contracts.
- Do not silently change meaning, nullability, defaults, or error behavior.
- Keep authentication, authorization, validation, and serialization responsibilities explicit.
- Document compatibility impact when an interface changes.

## Workflow Handoff

Return the contract, success/error semantics, ownership and side effects, compatibility notes, affected consumers, and next action.
