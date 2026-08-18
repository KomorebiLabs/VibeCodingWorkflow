# JD Loading Protocol — interview-coach v0.4

> **Companion to**: `PROGRESS-FORMAT.md` (JD checksum field), `SESSION-PROTOCOL.md` (JD onboarding).
> **Skill version**: 0.4.0

This file defines **how the AI finds, validates, and uses the user's Job Description (JD)** during an interview-coach session. The JD is the source of truth for the 4-dim scoring — without it, scores are unanchored and irreproducible.

---

## Why JD Anchoring Matters

Every score in `progress.md` references a specific JD clause. The `★ 补充项` mechanism extends the JD with skill-surfaced criteria. Together, they make scoring:

- **Reproducible** — two coaches running the same JD on the same user get near-identical scores.
- **Auditable** — you can see "this 4 came from JD §1.4, this 5 came from JD §2.1, this ★ came from the skill".
- **Adaptive** — when the user changes JD (job switch), scores can be re-anchored.

Without JD anchoring, the coach is just giving opinions. With it, it's giving **graded opinions against a fixed rubric**.

---

## §1 JD File Lookup Priority (4-tier + fallback)

The AI searches for a JD file in this priority order. First match wins.

| Tier | Location | Format | Notes |
|------|----------|--------|-------|
| **1** | `<project>/Information/coach/JD.md` | YAML front-matter + Markdown body | Project-local, most common. AI writes a copy of the path to `progress.md` header. |
| **2** | `<project>/Information/deepseek_Harness_JD.md` | Markdown | Legacy location from v0.3. Read but don't write. |
| **3** | `<project>/JDs/*.md` (any .md file with `# JD` heading) | Markdown | Loose-folder convention. AI picks the most recently modified file. |
| **4** | `references/templates/deepseek_Harness_JD.md` (skill builtin) | Markdown | Fallback to DeepSeek's harness-team JD. |
| **5 (v0.4 NEW)** | `references/templates/generic_Agent_Engineer_JD.md` (skill builtin) | Markdown | Generic Agent Engineer JD synthesized from public postings. |
| **6 (v0.4 NEW)** | User-pasted path or `JD:` instruction in chat | Depends | User explicitly provides path. |
| **7 (v0.4 NEW)** | Skip JD anchoring (user chooses) | (none) | Coach scores without JD anchor — all scores get `★ 补充项` marker. |

### What changed in v0.4

- v0.3 had only Tier 1–3 + abort on miss. v0.4 adds Tier 4–7 with explicit fallback semantics.
- The user is **always** asked which fallback to use (see §2 Onboarding below).

---

## §2 JD Onboarding (when no Tier 1–3 file is found)

When no Tier 1–3 JD file exists, AI does NOT abort. Instead, it runs the **onboarding flow** from `SESSION-PROTOCOL.md` §"JD Onboarding".

### Onboarding prompt (verbatim)

```
[interview-coach] No JD file found. Pick one:
1. Use the built-in DeepSeek Harness JD
   (covers Agent Harness research/engineering/product/PM roles — good general-purpose baseline)
2. Use the built-in Generic Agent Engineer JD
   (covers most LLM Engineer / Agent Engineer JD bullets from public postings — wider scope)
3. I'll paste a path to my own JD.md
4. Skip JD anchoring — score without JD baseline
   (★ 补充项 mechanism still works, but no per-dim anchoring; all scores advisory)
```

### Resolution

| Choice | Action |
|--------|--------|
| 1 | Copy `references/templates/deepseek_Harness_JD.md` to `<project>/Information/coach/JD.md`. Use that as the JD. |
| 2 | Copy `references/templates/generic_Agent_Engineer_JD.md` to `<project>/Information/coach/JD.md`. Use that. |
| 3 | Wait for user to paste path. Validate per §3. |
| 4 | Skip JD anchoring. All scores get `★ 补充项` marker. `progress.md` header `_JD file_` = `(none — no JD anchoring)`. |

### After onboarding

- Write the resolved JD path to `progress.md` header.
- Compute sha256 of the JD, write to `_JD checksum_`.
- Proceed with the module session.

If the user picked (4) "skip JD anchoring", they can come back later and run `/interview-coach jd-swap <path>` to anchor.

---

## §3 JD File Format Specification

A valid JD file is **YAML front-matter + Markdown body**.

### 3.1 Front-matter (required)

```yaml
---
title: <job title>
team: <team / org>
version: <semantic version of this JD, e.g. "2026.07">
last_updated: <YYYY-MM-DD>
---
```

### 3.2 Body sections (required, in order)

```markdown
# <title>

## 团队
<1-3 sentences about the team / org>

## 岗位能力
<numbered list of capabilities — this is the primary anchor for scoring>

## 权重
<capability -> weight 1-5 mapping; or use the order in ## 岗位能力 as implicit weight>

## 加分项
<optional — items that are nice-to-have, not core>

## 反模式
<optional — list of "do NOT" patterns; these drive the Adversarial dimension>

## 运营
<optional — production/ops expectations; these drive the Production dimension>

## 补充项 ★
<list of skill-surfaced items not in the original JD — see §4 below>
```

The skill uses `## 岗位能力` as the primary anchor, `## 反模式` + `## 运营` for Adversarial / Production, and `## 补充项 ★` for the `★ 补充项` mechanism.

### 3.3 Validation

When AI reads a JD file, it validates:

1. **Front-matter exists** and has `title`, `version` fields. If missing, warn user and proceed with defaults.
2. **`## 岗位能力` exists** and is non-empty. If missing, JD is unusable — fall through to next tier.
3. **`## 权重` exists** OR the order in `## 岗位能力` is treated as implicit weight (top = highest weight).
4. **MD5 hash** is computed and stored in `progress.md` header for future mismatch detection.

### 3.4 Minimal valid JD example

```yaml
---
title: Agent Engineer
team: Easy Agent Team
version: 2026.07
last_updated: 2026-07-01
---

# Agent Engineer

## 团队
做通用 Agent 框架，覆盖 single-agent / multi-agent / tool-use / memory。

## 岗位能力
1. 设计并实现 agent 主循环
2. 设计 tool 协议与 sandbox
3. 实现 memory 写入与读取
4. 设计 context 拼装策略
5. 部署 agent 到 production
6. 评估 agent 质量

## 权重
1. 5
2. 5
3. 4
4. 4
5. 4
6. 3

## 反模式
- happy path only
- 无 cost 视角
- 信任 LLM 输出

## 补充项 ★
- multi-tenant 隔离
- 对抗 prompt injection
- KV cache 优化
```

This minimal JD is enough to anchor all 4 dims.

---

## §4 The ★ 补充项 Mechanism (v0.4 clarified)

When the user says something that's NOT covered by `## 岗位能力` / `## 反模式` / `## 运营` / `## 补充项 ★` in the JD, the AI flags it with `★ 补充项` and asks: "要不要加进 JD 的 `## 补充项 ★` section?"

### Flow

1. **Coach detects an answer that doesn't anchor to any JD clause**.
   - Coach classifies the answer into one of the 4 dims anyway.
   - Coach writes the sub-criterion with `★ 补充项` prefix and `(无 JD 锚)` instead of `[JD §X.Y]`.

2. **Coach asks at module end (Step ③)**:
   ```
   The following items surfaced this module that aren't in your JD:
   1. KV cache invalidation (Adversarial ★)
   2. multi-tenant isolation (Production ★)
   3. Tool output schema versioning (Design ★)

   Want to add any of these to JD `## 补充项 ★` for future sessions?
   (yes add #1 and #3 / no / save to a separate "future additions" file)
   ```

3. **If user says yes**, AI appends to `JD.md` `## 补充项 ★` section. The item now becomes a regular JD anchor in future sessions.

4. **If user says no**, the item stays in `progress.md`'s Session History Notes but is never anchored.

### Traceability

Every `★ 补充项` in `progress.md` carries:

- The dim it belongs to
- The sub-criterion it represents
- The session number it first appeared in
- Whether the user accepted it into JD (yes/no)

This lets the user see "all the things the skill added to my JD over time" — useful for tracking how their thinking has expanded.

---

## §5 JD Swap Mid-Project

The user might switch jobs (or update their JD) mid-project. v0.4 handles this cleanly via the JD checksum mechanism.

### Detection

On every `/interview-coach resume`, AI:

1. Computes sha256 of the resolved JD file.
2. Compares to `_JD checksum_` in `progress.md` header.
3. If mismatch → triggers JD Swap flow.

### Flow

```
[AI detects JD mismatch]
Coach: "JD.md has changed since last session.
  - Last seen: <old_checksum>
  - Now: <new_checksum>
  - Last diff date: <last_updated field of old JD>

  How do you want to handle this?
  1. Re-anchor: invalidate all previous 4-dim scores (treat them as 'before')
  2. Keep scores: previous scores remain valid; only future rounds anchor to new JD
  3. Mixed: keep 'completed' modules' scores, but mark them as 'pre-JD-swap'; re-score 'in_progress' modules against new JD
"
```

Default is (3) Mixed — most users want historical data preserved but ongoing work aligned to the new JD.

### What gets written to progress.md

After JD swap, AI appends a meta Session History entry:

```md
### Session 00XX — YYYY-MM-DD (meta: JD swap)

- **Module**: (none — meta event)
- **Root**: (none)
- **Trigger**: `jd_swap`
- **End condition**: `jd_swap`
- **Old JD checksum**: sha256:abc...
- **New JD checksum**: sha256:def...
- **Re-anchor strategy**: (1) / (2) / (3)
- **Affected modules**: [list per the chosen strategy]
- **Notes**: User switched from <old JD title> to <new JD title>.
```

This is an audit trail. It does NOT count as a regular session.

---

## §6 JD & Multi-Project Setups

If the user has multiple projects (each with its own `module-map.yaml`), each project has its own JD.

The skill does NOT support one JD across multiple projects in v0.4 — too complex for the value. If needed, copy the JD to each project's `Information/coach/JD.md`.

`progress.md` always lives in the same directory as `module-map.yaml`, so multi-project isolation is automatic.

---

## §7 Built-in JD Templates

### `references/templates/deepseek_Harness_JD.md`

Pre-existing from v0.3. Covers Agent Harness research / engineering / product / PM roles. Suitable for users working on agent infrastructure (Agent Harness, LangChain, LangGraph, etc.).

### `references/templates/generic_Agent_Engineer_JD.md` (v0.4 NEW)

Synthesizes common JD bullets from public "LLM Engineer" / "Agent Engineer" / "AI Engineer" postings. Broader scope, less specific. Good default for users without a custom JD.

If you want to author this file, see SESSION-PROTOCOL.md Appendix C for the suggested sections.

---

## §8 Anti-Patterns in JD Authoring

### ❌ "Generic capability without a measure"

> "Understand LLM agents"

Useless for scoring. Better:

> "设计并实现 agent 主循环；覆盖 100 turn 场景的 token cost < $0.50 / turn"

### ❌ "List of tools without tradeoffs"

> "Use LangChain"

Useless. Better:

> "选择 LangChain vs LangGraph vs 自研，并能解释在当前项目里为什么选这个"

### ❌ "List of buzzwords"

> "LLM / RAG / Agent / Multi-agent / MCP / A2A"

Useless. Better to have one anchor per capability, each with specific behaviors.

### ❌ No `## 反模式` section

If `## 反模式` is empty, the Adversarial dimension has nothing to anchor to. The user will likely get a `not_covered` score, which the coach then flags as `深度不足`. So **always populate `## 反模式`**.

---

## §9 Worked Example: Onboarding Flow

```
[User runs /interview-coach for the first time]

[AI checks Tier 1: no <project>/Information/coach/JD.md]
[AI checks Tier 2: no <project>/Information/deepseek_Harness_JD.md]
[AI checks Tier 3: no <project>/JDs/*.md with # JD heading]

[AI emits onboarding prompt]
Coach: "[interview-coach] No JD file found. Pick one:
1. Use the built-in DeepSeek Harness JD
2. Use the built-in Generic Agent Engineer JD
3. I'll paste a path to my own JD.md
4. Skip JD anchoring"

[User picks 1]

[AI copies deepseek_Harness_JD.md to <project>/Information/coach/JD.md]
[AI writes progress.md header with path + sha256]
[AI proceeds with module state summary]

Coach: "Welcome. Using DeepSeek Harness JD as baseline. Here's where you are:
- ⬜ all modules not_started
What do you want to do? `/interview-coach start <module>` to begin, or `/interview-coach roadmap` for suggestions."
```

---

## Summary Cheat Sheet

| Concept | v0.3 | v0.4 |
|---------|------|------|
| JD lookup tiers | 3 (1-3) | 7 (1-7) |
| On no JD found | Abort | Onboarding flow with 4 choices |
| Generic fallback JD | none | `generic_Agent_Engineer_JD.md` |
| Skip JD anchoring | not supported | Option (4) in onboarding |
| JD swap handling | none | Auto-detect via sha256, 3 re-anchor strategies |
| `★ 补充项` traceability | implicit | explicit, with user prompt to add to JD |
| Multi-JD per project | not supported | not supported (one JD per project) |