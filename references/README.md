# References

This directory is a deep-reference library for the Komorebi Workflow.

## Loading Rule

References are **user-directed and opt-in**. An Agent must not open, summarize, copy, or apply a file in this directory merely because a skill, command, README, or another reference mentions it.

A reference may be read only when:

1. The user explicitly names the file;
2. The user asks for deeper coverage of the relevant topic; or
3. The Agent proposes a specific file, explains why it is needed, and the user approves.

When reading one, state the file and purpose first. Read only the relevant sections, not every reference in the directory.

## Priority

References are supplementary, not runtime policy. They never override:

- project `CLAUDE.md` / `AGENTS.md`
- the active spec and plan
- the Komorebi Workflow's Checkpoint and handoff rules
- the user's explicit testing boundary

In particular, `testing-patterns.md` does not require broad tests for a small task, and `definition-of-done.md` does not replace the Workflow's review and report gates.

## Catalog

| File | Use only when requested for |
|---|---|
| `accessibility-checklist.md` | deeper accessibility and inclusive UI review |
| `definition-of-done.md` | comparing a project-level completion standard |
| `observability-checklist.md` | deeper logs, metrics, tracing, and alert design |
| `orchestration-patterns.md` | advanced persona, sub-agent, or Agent Teams patterns |
| `performance-checklist.md` | detailed performance and Core Web Vitals review |
| `security-checklist.md` | deeper threat and security review |
| `testing-patterns.md` | focused testing patterns beyond the active task's planned boundary |
