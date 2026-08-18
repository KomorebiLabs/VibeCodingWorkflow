# Grading Rubric — interview-coach v0.4

> **Companion to**: `decision-tree.md` (which defines the 5-tier branching per round).
> **Skill version**: 0.4.0

The 5-tier rubric (`decision-tree.md` §2) decides **what happens next** (advance / repeat / 打穿).
The 4-dimensional rubric (this file) decides **what gets written to `progress.md`** at module end.

---

## Why Two Different Rubrics?

Because they answer different questions:

- **5-tier (decision-tree.md)** — "Did the user answer THIS specific question well enough to move on?" (per-round, per-question)
- **4-dim (this file)** — "How good is the user at THIS module OVERALL?" (per-module, persistent)

A user can answer a single L4 question with a `极强` (5-tier) but have weak module-level Adversarial scores (4-dim) because they only answered L1–L3 well. The two rubrics are independent.

---

## The 4 Dimensions

```
                  Design       Runtime
                    ↘           ↙
                     Module Score
                    ↗           ↖
              Adversarial   Production
```

Every module session is scored on all 4 dimensions. Each dimension is scored 1–5.

The **dimensions are not layers** — they are **orthogonal axes**. L1 (Concept) and L6 (Production) both score on Design; they just probe different aspects of Design.

| Dimension | What it measures | Anchored to JD section |
|-----------|-----------------|------------------------|
| **Design** | Can the user articulate the architecture / state model / abstractions correctly? | JD `岗位能力` section |
| **Runtime** | Can the user reason about execution: concurrency, ordering, error propagation, latency? | JD `岗位能力` + `工程要求` sections |
| **Adversarial** | Can the user think about failures: malicious inputs, prompt injection, deadlocks, race conditions, jailbreaks? | JD `工程要求` + `反模式` sections |
| **Production** | Can the user reason about deployment: cost, observability, scaling, ops, debugging? | JD `工程要求` + `运营` sections |

(v0.4 clarified: previously the dimensions said "design ↔ production" axis without explicit anchoring.)

---

## Sub-Criteria Per Dimension (v0.4 NEW)

In v0.3, each dimension was a single 1–5 score with no internal structure. Two coaches could score a user's Design as 3 vs 4 with no way to reconcile. In v0.4, each dimension is decomposed into **N sub-criteria**. The overall dim score = `N - (count of unsatisfied sub-criteria)`.

This makes scoring:

- **More reproducible** — coach and user can point to specific sub-criteria.
- **More debuggable** — `Weak Dim` in progress.md now points to a specific sub-criterion, not "Design is low".
- **More actionable** — user knows exactly what to study.

### Design (N=5 sub-criteria)

1. **Concept map** — names the core abstractions (state, tool, agent, loop) accurately.
2. **State model** — describes what state lives where (in-prompt vs persistent vs external).
3. **Tool boundary** — defines the tool contract (input schema, output schema, error semantics).
4. **Agent responsibility split** — can articulate which agent does what (in multi-agent cases).
5. **Failure modes (design-time)** — names the failure modes the design is meant to prevent.

Score = 5 - (count of unsatisfied sub-criteria)
- 5/5 = all sub-criteria covered → score 5
- 4/5 = 1 missed → score 4
- 3/5 = 2 missed → score 3
- 2/5 = 3 missed → score 2
- 1/5 = 4+ missed → score 1

### Runtime (N=4 sub-criteria)

1. **Concurrency** — handles parallel tool calls / async events / race conditions.
2. **Ordering & idempotency** — knows when order matters, can design idempotent ops.
3. **Error propagation** — models how errors flow back to the agent and what retry/circuit-breaker logic applies.
4. **Latency budget** — can articulate where the time goes (LLM call vs tool vs network vs serialization).

Score = 4 - (count of unsatisfied sub-criteria)
- 4/4 = all → 4
- 3/4 = 1 missed → 3
- 2/4 = 2 missed → 2
- 1/4 = 3 missed → 1
- 0/4 = 4 missed → "not_covered" (round did not probe runtime at all)

### Adversarial (N=5 sub-criteria)

1. **Prompt injection** — knows what it is, knows where it comes from, can articulate mitigation.
2. **Tool abuse** — knows a malicious tool output can re-prompt the agent, can design safeguards.
3. **Deadlock / livelock** — can name cases where agents get stuck (infinite loops, contradicting tools, circular reasoning).
4. **Jailbreak resilience** — knows the boundary between "user input" and "instruction", can design system-prompt hardening.
5. **Cost DoS** — knows an attacker can craft inputs to maximize token spend.

Score = 5 - (count of unsatisfied sub-criteria)

### Production (N=5 sub-criteria)

1. **Cost model** — can estimate token cost per turn / per task / per month at given scale.
2. **Observability** — names what to log (inputs, outputs, intermediate reasoning, tool calls, errors).
3. **Scaling** — knows where the bottleneck moves (LLM throughput, context length, tool latency) at 10x / 100x / 1000x scale.
4. **Ops & debugging** — can articulate how to debug a specific failed run from logs alone.
5. **Reliability** — can quantify an uptime/SLO target and design for graceful degradation.

Score = 5 - (count of unsatisfied sub-criteria)

---

## Coverage Gate: What If a Dimension Was Not Probed?

This is the **v0.4 hard rule H7** in action.

If during the module session, the user打穿 before L4 is reached, the Adversarial and Production dimensions will likely not be probed. In v0.3, the AI would still score them, often giving 3/5 by default. This was misleading.

In v0.4, the rule is:

- **If a dimension was not probed at any layer during this module session → score is `not_covered`** (literal string in progress.md).
- **`not_covered` counts as a gap**, not as a default 3.
- **Module-end output MUST flag**: "⚠️ Production / Runtime: not_covered (depth不足). Run `/interview-coach deep` to retry with L4–L6 forced."

This makes the 深度不足 penalty explicit and reversible.

---

## JD Anchor Usage

Every score on every dimension is anchored to a specific JD clause. The anchor is **traceable**, not vibes-based.

### Format

In the Module End output (`§4` below), for each dim, AI writes:

```
Design: 4 (5-1)
  - ✓ Concept map     [JD §1.1]
  - ✓ State model     [JD §1.2]
  - ✓ Tool boundary   [JD §1.3]
  - ✗ Agent split     [JD §1.4]  ← missed sub-criterion
  - ✓ Failure modes   [JD §1.5]
  ★ 补充项: 多租户隔离 (无 JD 锚)
```

Each `✓` / `✗` maps to:

- The sub-criterion name (from §"Sub-Criteria Per Dimension")
- The JD clause it anchors to (e.g. `JD §1.4`)
- For `★ 补充项`: explicitly marked, with "无 JD 锚" instead of a clause ref.

### Anchoring Rules

1. **Every `✓` MUST have a JD clause ref**. If a sub-criterion doesn't fit any JD clause, mark it `★ 补充项`.
2. **`★ 补充项` items count toward the score** (they're real content) but are flagged so the user knows "this is not in your JD — this is the skill adding a criterion".
3. **If a JD clause has multiple sub-criteria mapping to it**, list all of them under that clause.
4. **If the user explicitly addresses a `★ 补充项` from a previous session**, list it in this session's notes (carry-forward).

---

## Per-Layer Probing

Each layer (L1–L6) probes a specific combination of dimensions. Use this as a guide for which sub-criteria to focus on when writing questions.

| Layer | Primary dim | Secondary dim | What to probe |
|-------|-------------|---------------|---------------|
| L0 Module positioning | (none — meta layer) | (none) | "What is this module's responsibility / boundary / non-goals?" — does the user understand where this module sits? |
| L1 Concepts | Design | — | Concept map, naming, basic mental model |
| L2 Architecture | Design | Runtime | State model, control flow |
| L3 Engineering | Runtime | Design | Tool contracts, error handling, state mgmt |
| L4 Tradeoffs | Design | Runtime | Architectural choices, alternatives considered |
| L5 Adversarial | Adversarial | — | Failure modes, robustness |
| L6 Production | Production | — | Cost, observability, scaling |

The L0→L6 spread ensures that **all 4 dimensions are reachable in a full module session** — but only if the user doesn't打穿 early.

---

## Module End Output (Step ③)

At module end (`default_depth_reached` / `打穿` / `coverage_complete`), coach emits Step ③ — the canonical output that gets summarized into progress.md.

### Template

```md
## Module End — <module name>

### 1. Overall Score

- **Design**:       <score> (N-M: N satisfied, M unsatisfied)
- **Runtime**:      <score | not_covered>
- **Adversarial**:  <score | not_covered>
- **Production**:   <score | not_covered>
- **Module avg**:   <avg of non-`not_covered` scores, or "深度不足">

### 2. Per-Dimension Detail

**Design** (N=5):
- ✓ Concept map     [JD §X.Y]
- ✓ State model     [JD §X.Y]
- ✗ Tool boundary   [JD §X.Y]    ← missed sub
- ...

**Runtime** (N=4):
- ✓ ...
- ✗ ...

**Adversarial** (N=5):
- ...

**Production** (N=5):
- ...

### 3. JD Anchor Coverage

- **JD clauses hit verbatim**: N of M
- **★ 补充项 surfaced**: [list, or "none"]

### 4. Coverage Gate

- **Layers reached**: L1 ✅ / L2 ✅ / L3 ✅ / L4 ✅ / L5 ⚠️ / L6 ❌
- **深度不足?**: yes (L4–L6 not fully covered) | no (all 6 layers covered)
- **Recommend retry?**: yes (`/interview-coach deep`) | no

### 5. Cross-Module Patterns

(echo of cross_module_hooks from progress.md history; helps user see connections)
- e.g. "You mentioned KV cache in tool_use — same topic as context_engineering module."
- e.g. "You lack cost modeling here AND in memory module — consider joint study."

### 6. Next Steps

- Run `/interview-coach next` to start the next module by weight
- Run `/interview-coach weak` to see your weakest modules
- Run `/interview-coach deep` to retry this module with L4–L6 forced
```

---

## Worked Example

```md
## Module End — tool_use

### 1. Overall Score

- **Design**:       4 (5-1)
- **Runtime**:      3 (4-1)
- **Adversarial**:  2 (5-3)
- **Production**:   not_covered
- **Module avg**:   3.0 (3 dims covered; Production not_covered → 深度不足)

### 2. Per-Dimension Detail

**Design** (N=5):
- ✓ Concept map     [JD §2.1 "Tool 协议"]
- ✓ State model     [JD §2.1]
- ✓ Tool boundary   [JD §2.2]
- ✗ Agent split     [JD §2.3] ← user did not articulate who-owns-what across 3 tools
- ✓ Failure modes   [JD §2.4]
- ★ 补充项: MCP 协议适配 (无 JD 锚)

**Runtime** (N=4):
- ✓ Concurrency     [JD §3.1]
- ✓ Ordering        [JD §3.2]
- ✗ Error propagation [JD §3.3] ← user assumed tool errors throw exceptions; missed retry semantics
- ✓ Latency budget  [JD §3.4]

**Adversarial** (N=5):
- ✓ Prompt injection [JD §4.1]
- ✗ Tool abuse      [JD §4.2] ← user did not consider malicious tool output
- ✗ Deadlock        [JD §4.3] ← 打穿 before L5 fully covered
- ✗ Jailbreak       [JD §4.4]
- ✓ Cost DoS        [JD §4.5]

**Production** (N=5): not_covered

### 3. JD Anchor Coverage

- **JD clauses hit verbatim**: 12 of 18
- **★ 补充项 surfaced**: ["MCP 协议适配", "tool output schema versioning"]

### 4. Coverage Gate

- **Layers reached**: L1 ✅ / L2 ✅ / L3 ✅ / L4 ✅ / L5 ⚠️ / L6 ❌
- **深度不足?**: yes
- **Recommend retry?**: yes (`/interview-coach deep`)

### 5. Cross-Module Patterns

- User mentioned "KV cache invalidation on tool result" — same topic as context_engineering module.
- User lacks cost modeling here AND in memory module — joint study suggested.

### 6. Next Steps

- Run `/interview-coach deep tool_use` to retry with L4–L6 forced.
- After retry, run `/interview-coach next` to move to memory.
```

---

## Calibration Notes

### When two coaches disagree on a score

Re-check:

1. Are both applying the same N? (N=5 for Design / Adversarial / Production, N=4 for Runtime.)
2. Did both probe the same sub-criteria? If one coach never asked about Cost DoS, the other might score Adversarial 5/5 because the user nailed Cost DoS but the other coach never heard it. Score then becomes ambiguous.
3. Are both using the same JD version? (Use `progress.md`'s `_JD checksum_` to verify.)

### Why sub-criteria instead of single-score?

Because 3 in "Design" without saying WHICH 3 sub-criteria is useless. The user can't study for "Design" abstractly — they need to know "Tool boundary was the gap". Sub-criteria make the score actionable.

### Why N=5 for Design / Adversarial / Production but N=4 for Runtime?

Because Runtime's failure modes are typically fewer (concurrency / ordering / errors / latency), while Design has more surface (concepts / state / tools / agents / failures). N can be rebalanced per JD — if a JD emphasizes a specific sub-area, split it into 2 sub-criteria.

---

## Summary Cheat Sheet

| Dim | N | Sub-criteria |
|-----|---|--------------|
| Design | 5 | Concept map, State model, Tool boundary, Agent split, Failure modes |
| Runtime | 4 | Concurrency, Ordering, Error propagation, Latency |
| Adversarial | 5 | Prompt injection, Tool abuse, Deadlock, Jailbreak, Cost DoS |
| Production | 5 | Cost, Observability, Scaling, Ops, Reliability |

**Score formula**: `dim_score = N - (count of unsatisfied sub-criteria)`.

**Coverage rule**: dim not probed → `not_covered` (not default 3).

**Anchor rule**: every `✓` must have a JD clause ref; non-JD items get `★ 补充项`.