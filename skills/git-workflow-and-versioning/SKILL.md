---
name: git-workflow-and-versioning
description: Use when organizing commits, branches, releases, version bumps, tags, changelogs, or conflicts.
---

# Git Workflow And Versioning


## When to Use
Always. Every code change flows through git.

### 1. Commit Early, Commit Often
Each successful increment gets its own commit. Don't accumulate large uncommitted changes.
Commits are save points. If the next change breaks something, you can revert to the last known-good state instantly.

### 2. Atomic Commits
Each commit does one logical thing:

## The Save Point Pattern
This pattern means you never lose more than one increment of work. If an agent goes off the rails, `git reset --hard HEAD` takes you back to the last successful state.

## Pre-Commit Hygiene
Before every commit:
Automate this with git hooks:

## Release & Versioning
Commits are how *you* track change; a **version** is how your *consumers* track it. The moment anything else depends on your code — another team, a published package, a deployed client — "latest on main" stops being a sufficient answer t...

### Semantic Versioning
For anything with consumers, version `MAJOR.MINOR.PATCH` and let the number carry meaning:
The number is a promise, so make the code match it. A "patch" that changes behavior consumers relied on is a major change wearing a disguise (Hyrum's Law — see the `api-and-interface-design` skill). When unsure whether a change is breaki...

### Tag the release, and let the tag be the source of truth
A release is an immutable point in history, not a moving branch. Tag it so it can always be reproduced:
Derive the version from the tag rather than hand-editing it in scattered files, so the artifact, the tag, and the changelog can never disagree.

## Workflow Handoff
Return the smallest useful result: decision or change, scope, evidence, unresolved risk, and the next workflow handoff.
