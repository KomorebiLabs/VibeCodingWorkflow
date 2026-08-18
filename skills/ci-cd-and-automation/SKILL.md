---
name: ci-cd-and-automation
description: Use when creating or changing CI/CD pipelines, automated quality gates, or deployment workflows.
---

# CI/CD and Automation

Automate repeatable quality and delivery steps without making every check slow or fragile.

## Pipeline Method

1. Identify the repository's build, test, lint, artifact, and deployment commands.
2. Separate fast feedback from expensive checks.
3. Make dependencies, secrets, permissions, caches, and environments explicit.
4. Define the failure signal and how to diagnose it.
5. Add deployment, monitoring, and rollback only when the project needs delivery automation.

## Rules

- Prefer deterministic, reproducible commands.
- Pin important tool versions and document required services.
- Keep credentials out of logs and source; grant jobs minimum permissions.
- Avoid duplicating local commands in CI with subtly different behavior.
- Do not add integration or end-to-end stages unless they protect a meaningful risk.

## Workflow Handoff

Provide pipeline changes, execution order, environment inputs, quality gates, artifacts, failure diagnosis, and deployment notes.
