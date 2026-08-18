# Decision Tree — interview-coach v0.4

> **Companion to**: `grading-rubric.md` (4-dim scoring), `dialectical-template.md` (output format).
> **Skill version**: 0.4.0

This file defines the **6 root nodes** × **7 layers (L0–L6)** decision tree that drives question selection, the **5-tier branching** that decides what happens after each answer, and the **question pool rotation** (v0.4 NEW) and **auto-hint mechanism** (v0.4 NEW).

---

## §1 The 6 Root Nodes

The skill has 6 root nodes. Each maps to a major Agent engineering competency. The mapping from project modules → roots is set in `module-map.yaml` (see `project-templates/module-map-template.yaml`).

| Root | Title | Competency area |
|------|-------|-----------------|
| **A** | Agentic Loop & State Machine | The core control loop: how the agent thinks, decides, executes, observes, repeats. |
| **B** | Tool Use & External I/O | Tool protocol, tool selection, tool error handling, sandboxing. |
| **C** | Memory & Persistence | Conversation memory, working memory, episodic vs semantic, retrieval. |
| **D** | Planning & Multi-Step Reasoning | Task decomposition, replanning, backtracking, sub-goal generation. |
| **E** | Context Engineering | Prompt construction, context window mgmt, KV cache, in-prompt state. |
| **F** | Evaluation, Observability & Ops | How you measure, debug, ship, monitor an Agent in production. |

**Fallback**: When a project module's `tree_root` is empty/null in `module-map.yaml`, the skill rotates through all 6 roots (1 question per root, then repeat). See v0.2 §3.

---

## §2 The 5-Tier Branching

After every user answer, the coach classifies the answer into one of 5 tiers. Each tier drives a different next action.

| Tier | Definition | Branching action |
|------|------------|------------------|
| **未答** (No answer) | User said nothing, said "我不知道", went off-topic, or asked for a hint without trying. | **Auto-hint level 1** (v0.4 NEW), then re-ask same question. If still 未答 after hint → 打穿. |
| **含糊** (Vague) | User gave an answer, but missing key elements; partial understanding; correctness < 60%. | **Repeat the same layer**. If `consecutive_含糊_count >= 1` AND hint-1 already given → 打穿. |
| **合理** (Reasonable) | Covers the core concept(s), even if shallow; correctness 60–80%. | **Advance one layer**. |
| **很强** (Strong) | Covers the core + edge cases + non-obvious considerations; correctness 80–95%. | **Advance two layers**. |
| **极强** (Exceptional) | Above + articulates tradeoffs the coach didn't prompt for; correctness > 95%. | **Advance three layers** (may skip entire layers). |

### What 打穿 means

`打穿` (literally "punch through") is the failure mode where the user cannot make progress past a layer. In v0.3, it triggered after 2 consecutive `含糊` answers. In v0.4:

- 1st `含糊` → emit hint level 1 automatically (do NOT打穿 yet)
- 2nd `含糊` after hint → 打穿 (session ends, mark as 深度不足)

This gives the user one automatic rescue per layer before failure, which is fairer for genuinely hard material.

### Layer Advancement Tracking

`current_layer` advances by 1 (合理) / 2 (很强) / 3 (极强) per round. The `coverage` map (L0–L6) is updated to mark which layers have been probed (✅ / ⚠️ / ❌).

- `✅` = user gave `合理` or better on this layer
- `⚠️` = user gave `含糊` on this layer (or hint was given)
- `❌` = layer never reached

---

## §3 The 7 Layers

Each round probes one layer. The default flow advances L1 → L2 → L3 → L4 → L5 → L6 (modulated by tier-based skipping).

| Layer | Title | Primary focus | Dim (per `grading-rubric.md`) | Question count (default) |
|-------|-------|---------------|-------------------------------|---------------------------|
| **L0** | Module Positioning & System Boundary (v0.4 NEW) | What does this module do? What's its responsibility? What's its non-goal? | (no dim — meta layer) | 1 (always) |
| **L1** | Concepts | Define core terms. Can the user name the parts? | Design | 1 |
| **L2** | Architecture | Where do the parts live? How do they connect? | Design + Runtime | 1 |
| **L3** | Engineering | How are contracts enforced? How do errors flow? | Runtime | 1 |
| **L4** | Tradeoffs | What alternatives exist? Why pick this one? | Design + Runtime | 1 |
| **L5** | Adversarial | What can go wrong from an attacker's perspective? | Adversarial | 1 |
| **L6** | Production | What does this cost / how does it scale / how do you debug it? | Production | 1 |

**Default depth**: 5 (covers L1–L5). With `/interview-coach deep`, depth is 7 (L0 + L1–L6 forced). With `/interview-coach quick`, depth is 3 (L1–L3 only).

---

## §4 L0: Module Positioning (v0.4 NEW)

In v0.3, the first question of every module was just "let's start with the basics — what's an agentic loop?" This was wasted — the user often already had the basics and got bored.

In v0.4, the first question is **meta**: where does this module sit in the system?

### L0 Question Template (per root)

- **A (Agentic Loop)**: "在你的 Agent 系统里，'agentic loop' 这个概念对应的是哪个组件？它和其他组件（如 tool、memory）的边界在哪里？"
- **B (Tool Use)**: "在你的项目里，'tool use' 这一层负责什么？它和 prompt 层、execution 层的边界怎么划分？"
- **C (Memory)**: "在你的 Agent 里，'memory' 包含哪些类别？哪些不算 memory（例如：当前 turn 的 state）？"
- **D (Planning)**: "你的 'planner' 是一个组件、一种 prompt pattern、还是一次调用？"
- **E (Context Engineering)**: "你怎么定义 'context'？它和 'prompt'、'state' 的关系是什么？"
- **F (Evaluation)**: "你的 'evaluation' 是离线测试、在线监控、还是两者？各自的边界在哪？"

### L0 evaluation

L0 is **not scored on the 4 dims**. It is a comprehension check that, if failed, signals the user needs L1 prep first.

If user fails L0 (`含糊` or worse):

- Coach says: "Looks like L1 概念层 might be a gap. Want me to start there, or skip to a deeper layer if you're already familiar?"
- Do NOT打穿 on L0 failure — give the user the option.

If user passes L0 (`合理` or better):

- Coach advances directly to L1.

### L0 is mandatory unless `/quick`

`/quick` skips L0. All other modes include it.

---

## §5 Question Pool Rotation (v0.4 NEW)

In v0.3, every root had 1 L1 question, 1 L2 question, etc. — total 7 questions. After one full module session, the user could memorize the question order. v0.4 adds **question pools**.

### Per-module config

In `module-map.yaml`, each module can declare:

```yaml
modules:
  - name: tool_use
    tree_root: B
    default_depth: 5
    question_pool_size: 3   # v0.4 NEW
    pools:
      L1: ["tool schema 定义", "tool error 分类", "tool 选择策略"]
      L2: ["tool 与 agent 的边界", "tool 与 memory 的关系", "tool 编排"]
      L3: ["tool 重试语义", "tool 幂等性", "tool 超时处理"]
      L4: ["同步 vs 异步 tool", "工具组合的复杂度", "tool 协议版本管理"]
      L5: ["tool output 注入", "tool abuse 防御", "恶意 tool 源"]
      L6: ["tool latency 监控", "tool 成本模型", "tool 调试可观测性"]
```

Each layer now has N questions. The coach randomly picks one per round (seeded by session number so repeats don't immediately repeat).

### Without pools configured

If `module-map.yaml` doesn't have `pools`, the skill falls back to v0.3's single-question-per-layer mode (deterministic). The skill still works.

### Recommended pool sizes

| Module criticality | Pool size per layer |
|--------------------|---------------------|
| core | 3 |
| important | 2 |
| auxiliary | 1 (fall back to v0.3) |

---

## §6 Auto-Hint Mechanism (v0.4 NEW)

In v0.3, hints were only emitted when the user explicitly invoked `/interview-coach hint N`. Many users didn't know to ask, so they'd打穿 when they could have made progress.

v0.4 adds **automatic hinting** triggered by `consecutive_含糊_count`.

### Trigger logic

After each round:

```
if tier == 未答:
    if consecutive_未答_count == 0:
        emit auto-hint level 1
        re-ask same question
    elif consecutive_未答_count == 1:
        打穿 (with reason: "user could not answer even with hint")
elif tier == 含糊:
    if consecutive_含糊_count == 0:
        emit auto-hint level 1
        re-ask same question (do NOT advance layer)
    elif consecutive_含糊_count == 1:
        打穿 (with reason: "user could not progress past Lx even with hint")
elif tier == 合理:
    advance 1 layer
elif tier == 很强:
    advance 2 layers
elif tier == 极强:
    advance 3 layers
```

### Hint levels

Same as `/interview-coach hint N`:

| Level | What coach emits | Example |
|-------|------------------|---------|
| 1 | Concept cue — name the concept the user is dancing around | "这道题问的是 prompt injection — 你的答案里好像提到了 system prompt 被覆盖，那是同一个问题。" |
| 2 | Analogy — map the concept to a familiar domain | "想象一个 SQL 注入：user input 拼接到了 query 里。Prompt injection 是同一个机制搬到 LLM。" |
| 3 | Near-answer — give the answer in disguised form | "如果 system prompt 写在字符串里，被 user input 替换，那这就是 injection。Mitigation: 把 user input 和 system prompt 分开存。" |

Hint 3 is essentially the answer. Use sparingly.

### Auto-hint output format

```
[Auto-hint level 1]
<the hint text>
[Re-asking same question]
<the original question, verbatim>
```

The auto-hint is logged to `progress.md`'s `help_invoked` field as `auto-hint-1`. This lets future analysis see where the user struggled.

---

## §7 Per-Root Question Instances

Below are the **default** question pools per root (one per layer, v0.3 style). Use as seed if `pools` are not in `module-map.yaml`.

### Root A: Agentic Loop

- **L0**: "在你的 Agent 系统里，'agentic loop' 对应的是哪个组件？它和 tool、memory 的边界？"
- **L1**: "一个 agentic loop 包含哪几步？最少几步？最多几步？"
- **L2**: "loop 里的 state 在哪里维护？in-memory / in-prompt / external store 各有什么 trade-off？"
- **L3**: "loop 里一个 tool error 发生后，agent 该怎么反应？3 种合理处理方式。"
- **L4**: "为什么不让 agent 在每一步都重新思考所有可能性？loop truncation 的代价是什么？"
- **L5**: "恶意 tool output 能让 agent loop 卡死吗？怎么设计 circuit breaker？"
- **L6**: "一个 loop 跑 100 turn 大概多少 token？跑 1000 turn 呢？loop cost model 怎么算？"

### Root B: Tool Use

- **L0**: "在你的项目里，'tool use' 负责什么？和 prompt 层、execution 层的边界？"
- **L1**: "tool 的 contract 包含哪些字段？input schema / output schema / error schema。"
- **L2**: "tool 调用是同步还是异步？同步调用 block loop，异步怎么管理？"
- **L3**: "tool 超时、tool 报错、tool 返回非预期结果，3 种情况分别怎么处理？"
- **L4**: "tool 数量上限是多少？10 个工具和 100 个工具，agent 选择行为会怎么变？"
- **L5**: "如果 tool 的 output 是 user-controlled（例如：搜索 API 返回了 attacker 的内容），agent 会被 prompt inject 吗？"
- **L6**: "tool 调用 latency 占总 loop time 的多少？怎么监控 tool SLA？"

### Root C: Memory

- **L0**: "在你的 Agent 里，'memory' 包含哪些类别？哪些不算 memory？"
- **L1**: "区分 working memory / episodic memory / semantic memory。3 类的写入时机？"
- **L2**: "memory 存在哪？in-prompt / vector store / SQL / KV？4 种存储的取舍。"
- **L3**: "memory 写入失败、memory 冲突、memory 过期，3 种情况怎么处理？"
- **L4**: "memory retrieval 怎么排序？recency / relevance / frequency / hybrid？"
- **L5**: "memory 投毒：如果 attacker 能写入你的 memory store，agent 会怎么被操纵？"
- **L6**: "memory 增长到 10GB / 100GB / 1TB，存储 / 检索成本怎么变？怎么 lifecycle？"

### Root D: Planning

- **L0**: "你的 'planner' 是组件、prompt pattern、还是一次调用？"
- **L1**: "一个 plan 包含哪些要素？sub-goal / dependency / ordering / stopping criteria。"
- **L2**: "plan 存在哪？每次重新生成、还是 persistent？怎么处理跨 turn 的 plan state？"
- **L3**: "plan 失败、plan 卡住、plan 与 reality 不一致，3 种情况怎么处理？"
- **L4**: "plan granularity 太粗 / 太细，2 种情况的代价。"
- **L5**: "plan 被 prompt inject：attacker 在 tool output 里塞了 plan hijacking 指令，agent 怎么发现？"
- **L6**: "plan 调用的 LLM cost 占总 cost 多少？plan 缓存能省多少？"

### Root E: Context Engineering

- **L0**: "你怎么定义 'context'？它和 'prompt'、'state' 的关系？"
- **L1**: "context 包含哪些 section？system / user / tool output / memory / retrieved docs。"
- **L2**: "context 怎么拼装？template / dynamic assembly / function calling？"
- **L3**: "context 超过 window 怎么办？truncation / summarization / retrieval？3 种 trade-off。"
- **L4**: "KV cache 怎么 invalidation？tool 调用、memory 更新、retrieved docs 变化 3 种情况。"
- **L5**: "retrieved doc 里包含 prompt injection，agent 会被 hijack 吗？怎么防御？"
- **L6**: "context 拼装的 latency 和 cost 占总 loop time 多少？怎么优化？"

### Root F: Evaluation & Observability

- **L0**: "你的 'evaluation' 是离线、在线、还是两者？边界在哪？"
- **L1**: "区分 unit eval / integration eval / human eval / LLM-as-judge。各自的优劣。"
- **L2**: "eval 的 ground truth 怎么来？human-labeled / synthetic / programmatic？"
- **L3**: "eval pipeline 失败、eval 结果漂移、eval 与 prod 不一致，3 种情况怎么处理？"
- **L4**: "offline eval 通过率高，但 prod 失败率高，why？怎么 reconcile？"
- **L5**: "attacker 针对 eval 系统下手 (goodhart's law)，怎么发现和防御？"
- **L6**: "eval pipeline 的 cost / latency 多少？production 监控覆盖多少？"

---

## §8 Module-End Logic (when to stop the module session)

A module session ends when ANY of these conditions are met:

1. **`default_depth_reached`** — `round_count >= module.default_depth` (default 5, max 7).
2. **`打穿`** — see §2.
3. **`coverage_complete`** — all 6 layers (L1–L6) have been marked `✅`.
4. **`user_pause`** — user invokes `/interview-coach pause`.
5. **`deep_exhausted`** — depth=7 reached without coverage_complete; mark as 深度不足 + suggest retry.

After any end condition except `user_pause`, coach emits **Step ③** (Module End output, see `grading-rubric.md` §4) AND **auto-writes `progress.md`** (see `SESSION-PROTOCOL.md` §"Module Session End").

---

## §9 Mapping: Module → Root → Question Pool

The mapping is set in `module-map.yaml`. Each module declares:

```yaml
- name: <module-name>
  tree_root: <A | B | C | D | E | F | null>
  default_depth: <3-7>
  weight: <core | important | auxiliary>
  pools:
    L1: [<q1>, <q2>, ...]
    L2: [...]
    ...
```

If `tree_root` is null, the skill rotates through all 6 roots (1 question per root per round). See `project-templates/module-map-template.yaml` for a full example.

---

## §10 Worked Round Trace

```
[Coach asks L1 question for Root B (Tool Use)]
Q: "tool 的 contract 包含哪些字段？input schema / output schema / error schema。"

[User answers]
A: "input schema 包含参数名和类型。output 就是返回值。error 是 throw exception。"

### Step ① — Dialectical Evaluation
... (per dialectical-template.md)

### Step ② — Round Summary
... (per dialectical-template.md)

[Coach classifies tier: 合理]
[Coach advances: L1 → L2]

[Coach asks L2 question for Root B]
Q: "tool 调用是同步还是异步？同步调用 block loop，异步怎么管理？"

...
```

---

## Summary Cheat Sheet

| Concept | v0.3 | v0.4 |
|---------|------|------|
| Layer count | 6 (L1–L6) | 7 (L0–L6) |
| L0 | none (skipped) | Mandatory "module positioning" question |
| Question per layer | 1 (deterministic) | N (pool rotation, seeded random) |
| 打穿 trigger | 2 consecutive 含糊 | 2 consecutive 含糊 AFTER auto-hint |
| Auto-hint | none | consecutive_含糊_count ≥ 1 → emit level-1 hint |
| Default depth | 5 | 5 (configurable 3–7) |