---
name: source-driven-development
description: Use when framework, library, protocol, or platform behavior must be confirmed from authoritative current sources.
---

# Source-Driven Development

Anchor implementation decisions in authoritative documentation and the actual installed versions.

## Process

1. Identify the language, framework, library versions, runtime, and feature involved.
2. Locate the official documentation, source, release notes, or API reference for that version.
3. Extract the exact contract, constraints, and supported pattern needed for this task.
4. Implement the smallest compatible change.
5. Cite the source and record version-sensitive assumptions.

## Source Priority

1. Official documentation or API reference
2. Official release notes, changelog, or repository source
3. Standards references such as MDN, web.dev, or WHATWG
4. Community material only to locate a lead, never as final authority when an official source exists

## Rules

- Read the project's dependency files; do not mix APIs from different versions.
- Verify the specific feature page, not an entire documentation site.
- If documentation conflicts with existing project code or observed behavior, surface the conflict with version and evidence.
- If the official source does not answer the question, mark the decision unverified instead of guessing.
- Cite only facts that affect the current implementation decision.

## Workflow Handoff

Return the source and version consulted, relevant fact, implementation decision, citation, and unresolved discrepancy.
