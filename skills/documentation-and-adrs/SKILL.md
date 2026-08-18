---
name: documentation-and-adrs
description: Use when an architectural decision, public contract, or implementation fact must remain understandable later.
---

# Documentation and ADRs

Write the smallest durable document that preserves context future readers cannot recover from code alone.

## Choose the Document

- **ADR**: why a significant architectural or boundary decision was made.
- **Spec**: what the system or feature must do and not do.
- **Plan**: how the next implementable tasks are ordered.
- **Developer report**: what a task delivered, obstacles, solutions, and reflection.
- **Learning/contract note**: implementation facts, schemas, invariants, or cross-file relationships.

Match the project's existing directory and naming convention before creating a new document.

## ADR Minimum Shape

```markdown
# Decision: <title>
- Status: proposed | accepted | superseded
- Context: what forced the decision
- Decision: what we will do
- Consequences: benefits, costs, and risks
- Alternatives: serious options rejected and why
```

## Rules

- Record decisions, not a transcript.
- Link affected code, specs, and follow-up tasks.
- Keep facts separate from assumptions and open questions.
- Update stale documents when implementation changes the contract.
- Do not document obvious code or throwaway experiments.

## Workflow Handoff

State document type, destination, audience, durable conclusion, and links to related work.
