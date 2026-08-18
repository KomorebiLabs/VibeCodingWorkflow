# Progress File Format — interview-coach v0.4

> **File location**: `<project>/Information/coach/progress.md`
> **Gitignored**: yes (see `project-templates/.gitignore-template`)
> **Skill version**: 0.4 (introduces persistent state schema)

This file defines the persistent state schema for interview-coach sessions. It is the single source of truth that lets `/interview-coach resume` restore a session across days or weeks. Without this schema, the coach cannot pick up where it left off — every session would start from zero.

---

## Why This File Exists

In v0.3, the coach's internal state (`current_root`, `current_layer`, `coverage`, `round_count`, `consecutive_含糊_count`) lived only in the AI's working memory. This had three failure modes:

1. **Resume impossible** — `/interview-coach resume` had no state to load.
2. **Module handoff broken** — the user could not pause module A and resume module B without losing A's progress.
3. **Historical analysis impossible** — `/interview-coach weak` (list weakest modules) had no data to query.

v0.4 fixes all three by appending structured entries to `progress.md` after every module.

---

## File Structure (Three Sections)

`progress.md` is **append-only**. It has three top-level sections, separated by `---` rules.

### Section 1: File Header

```md
# interview-coach Progress Log

_Project_: <project name from module-map.yaml or "unknown">
_JD file_: <absolute path to the JD.md being used>
_JD checksum_: <sha256 hash of JD.md at session start>
_Skill version_: 0.4
_Created_: YYYY-MM-DD
_Last updated_: YYYY-MM-DD (session NNNN)
```

The **JD checksum** is the load-bearing field for `★ 补充项` traceability: if the user changes `JD.md` mid-project, the next session detects the mismatch and prompts the user to confirm "JD has changed — re-anchor baseline scores? (yes/no)".

### Section 2: Module State Map

The **current** state of every module — used by `/interview-coach resume` and `/interview-coach progress`.

```md
## Module State Map

| Module | Root | Weight | Status | Last Score | Weak Dim | Updated |
|--------|------|--------|--------|------------|----------|---------|
| agentic_loop | A | core | in_progress | — | — | 2026-07-10 |
| tool_use | B | core | paused | 3.5 | L5 Adversarial | 2026-07-09 |
| memory | C | core | not_started | — | — | — |
| planner | D | core | not_started | — | — | — |
| context_engineering | E | core | completed | 4.0 | L6 Production | 2026-07-08 |
| evaluation | F | core | not_started | — | — | — |
| permissions | (fallback) | important | not_started | — | — | — |
```

Field semantics:

- **Status**: `not_started` | `in_progress` | `paused` | `completed` | `打穿`
- **Last Score**: average of the 4 dimensions at module end (rounded to 0.5). Empty if `not_started` or `in_progress`.
- **Weak Dim**: the dim with the lowest absolute score in the last session. Used by `/interview-coach weak`.
- **Updated**: ISO date of the last state change for this module.

### Section 3: Session History Log (append-only)

Every module session appends one entry here. This is the **chronological audit trail**.

```md
## Session History

### Session NNNN — YYYY-MM-DD HH:MM

- **Module**: <module name>
- **Root**: <A–F or "fallback">
- **Trigger**: `start` | `resume` | `next`
- **End condition**: `default_depth_reached` | `打穿` | `user_pause` | `coverage_complete`
- **Rounds**: <integer>
- **Coverage**: L1 ✅ / L2 ✅ / L3 ✅ / L4 ✅ / L5 ⚠️ / L6 ❌
- **4-dim scores**: Design=N Runtime=N Adversarial=N Production=N (or `not_covered`)
- **Weak layer**: Lx or "none"
- **JD anchor coverage**: N of M clauses hit verbatim
- **★ supplement items surfaced**: [list, or "none"]
- **help_invoked**: [list of user requests for `explain` / `hint level=N` / "我不会"]
- **cross_module_hooks**: [list of other modules where the user said similar things — see dialectical-template.md §2.5]
- **Notes**: [1–3 sentences — what stood out, what to revisit next time]

---

### Session NNNN — YYYY-MM-DD HH:MM
...
```

The history is **append-only**. When a session overwrites a previous one (e.g. user redoes module X), the OLD entry stays (it's an audit trail); the new entry is appended. The Module State Map is what shows "current state" — the history shows "what happened".

---

## Field Schemas (machine-parseable)

These fields have fixed schemas so future tooling can parse progress.md programmatically.

### `Module` field

The `name` field from `module-map.yaml`. Validated against `module-map.yaml` keys.

### `Root` field

Single character `A` | `B` | `C` | `D` | `E` | `F` | `fallback`.

`fallback` is used when the module's `tree_root` is null/empty in `module-map.yaml` (v0.2 4-category rotation).

### `4-dim scores` field

Format: `Design=N Runtime=N Adversarial=N Production=N`

- `N` is an integer 1–5.
- Use `not_covered` if a dimension was not probed (e.g. L4 never reached for this module).
- If 打穿 happens at L2 before L4-L6 are reached, Production and Runtime will be `not_covered` and the user gets the "深度不足" penalty automatically.

### `Coverage` field

Format: `L1 <icon> / L2 <icon> / ... / L6 <icon>`

Icons:
- `✅` = fully covered (5/5 or 4/5 answer given)
- `⚠️` = partially covered (3/5 or "含糊" answer)
- `❌` = not covered (打穿 happened before this layer)

### `help_invoked` field

Array of strings. Each entry is one of:

- `"explain"` — user requested `/interview-coach explain`
- `"hint-1"`, `"hint-2"`, `"hint-3"` — user requested hints
- `"我不会"` — user verbally said they couldn't answer

This is used to compute "user's frustration level" — if a user invokes `help` on a core module, the skill should suggest a `quick` mode on next run.

---

## When AI Writes

AI MUST append a Session History entry **at every one** of these triggers:

1. **End of a module session** — `default_depth_reached` | `打穿` | `user_pause` | `coverage_complete`.
2. **User invokes `/interview-coach pause`** mid-module (partial round counts as a session — `End condition: user_pause`, `Rounds: <count so far>`).
3. **Mid-session JD swap** — write a meta entry with `End condition: jd_swap`, recording the old vs new JD checksums.
4. **User invokes `/interview-coach end`** — write a final session entry with `End condition: session_end` and any unfinished modules marked `paused`.

The Module State Map MUST be updated in the same write. AI updates the affected row (or adds a new row for new modules).

---

## When AI Reads

AI MUST read progress.md at the following triggers:

| Trigger | What AI reads |
|---------|--------------|
| `/interview-coach resume` | Module State Map + last Session History entry for the active module |
| `/interview-coach progress` | Module State Map only |
| `/interview-coach weak` | Last `4-dim scores` for every `completed` module, sorted ascending |
| `/interview-coach roadmap` | Module State Map → suggests next `not_started` module by weight (core > important > auxiliary) |
| Any module start | Module State Map → ensure no in_progress module is left dangling |

---

## Worked Example

```md
# interview-coach Progress Log

_Project_: easy-agent
_JD file_: /Users/me/projects/easy-agent/Information/deepseek_Harness_JD.md
_JD checksum_: sha256:abc123...
_Skill version_: 0.4
_Created_: 2026-07-05
_Last updated_: 2026-07-10 (session 0003)

## Module State Map

| Module | Root | Weight | Status | Last Score | Weak Dim | Updated |
|--------|------|--------|--------|------------|----------|---------|
| agentic_loop | A | core | completed | 3.75 | L5 Adversarial | 2026-07-08 |
| tool_use | B | core | in_progress | — | — | 2026-07-10 |
| memory | C | core | not_started | — | — | — |
| planner | D | core | not_started | — | — | — |
| context_engineering | E | core | completed | 4.0 | L6 Production | 2026-07-07 |
| evaluation | F | core | not_started | — | — | — |
| permissions | (fallback) | important | not_started | — | — | — |

## Session History

### Session 0001 — 2026-07-05 14:30

- **Module**: context_engineering
- **Root**: E
- **Trigger**: `start`
- **End condition**: `default_depth_reached`
- **Rounds**: 5
- **Coverage**: L1 ✅ / L2 ✅ / L3 ✅ / L4 ✅ / L5 ✅ / L6 ⚠️
- **4-dim scores**: Design=4 Runtime=4 Adversarial=4 Production=4
- **Weak layer**: L6 Production
- **JD anchor coverage**: 5 of 7 clauses hit verbatim
- **★ supplement items surfaced**: ["multi-tier cache design"]
- **help_invoked**: []
- **cross_module_hooks**: []
- **Notes**: User has strong design instincts; production cost modeling is the gap.

### Session 0002 — 2026-07-08 10:15

- **Module**: agentic_loop
- **Root**: A
- **Trigger**: `start`
- **End condition**: `打穿`
- **Rounds**: 4
- **Coverage**: L1 ✅ / L2 ⚠️ / L3 ⚠️ / L4 ❌ / L5 ❌ / L6 ❌
- **4-dim scores**: Design=3 Runtime=not_covered Adversarial=not_covered Production=not_covered
- **Weak layer**: L2 Design (打穿 happened here, did not reach L4-L6)
- **JD anchor coverage**: 3 of 7 clauses hit verbatim
- **★ supplement items surfaced**: ["dead-loop circuit breaker", "state machine completeness"]
- **help_invoked**: ["我不会", "hint-2"]
- **cross_module_hooks**: ["user mentioned 'KV cache' — revisit in context_engineering"]
- **Notes**: User打穿 on L2; L4-L6 not reached. Need to retry with `[deep]` flag.

### Session 0003 — 2026-07-10 16:00

- **Module**: tool_use
- **Root**: B
- **Trigger**: `start`
- **End condition**: `user_pause`
- **Rounds**: 2
- **Coverage**: L1 ✅ / L2 ⚠️ / L3 ❌ / L4 ❌ / L5 ❌ / L6 ❌
- **4-dim scores**: (mid-session, not finalized)
- **Weak layer**: (mid-session)
- **JD anchor coverage**: (mid-session)
- **★ supplement items surfaced**: []
- **help_invoked**: []
- **cross_module_hooks**: ["user referenced 'sandbox for tools' — same topic as permissions module"]
- **Notes**: User paused to take a call. Module still in progress.
```

---

## Privacy & Gitignore

`progress.md` contains:

- The user's verbal answers (paraphrased in `Notes`)
- Their 4-dim scores
- Their weak layers (what they're bad at — sensitive)

This file MUST be gitignored. The template at `project-templates/.gitignore-template` covers this:

```
progress.md
Information/coach/state/
*.local.yaml
```

If the user wants a "team-visible" version (e.g. for a coach to review their team's progress), they can opt in by removing `progress.md` from `.gitignore` — but this is opt-in, not default.

---

## Failure Modes & Recovery

### progress.md is corrupted or deleted

AI treats the next session as a fresh start — every module goes back to `not_started`. AI explicitly tells the user: "I couldn't find a valid progress.md — starting fresh. Your previous 4-dim scores are lost. To prevent this in the future, make sure progress.md is in your `.gitignore` exceptions or use cloud sync."

### progress.md has stale entries (very old sessions)

Keep them — they are audit trail. But the Module State Map is always the source of truth for "current state".

### User has multiple parallel sessions (e.g. one per project)

Each project has its own `Information/coach/progress.md`. AI only reads the one for the current project (identified by `module-map.yaml` location).

### JD.md changes mid-project

The JD checksum in the file header no longer matches. AI detects this on next session start, prompts the user: "JD.md has changed since last session (was X, now Y). Want to re-anchor baseline scores? (yes — invalidate prior scores; no — keep them)". Default is `yes` because JD is the source of truth for scoring.

---

## Schema Versioning

If the progress.md schema changes in a future version, AI:

1. Detects the old version via the `_Skill version_` field in the file header.
2. Migrates the file in-place (or copies to `progress.md.bak` and writes a new one).
3. Logs the migration in the Session History as a meta-entry with `End condition: schema_migration`.

The current schema is v0.4. Backward compat with v0.3 (no schema at all) is impossible — progress.md did not exist as a structured file in v0.3.