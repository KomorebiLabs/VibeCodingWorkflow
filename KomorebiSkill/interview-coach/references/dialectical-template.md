# Dialectical Feedback Template — interview-coach v0.4

> **Companion to**: `decision-tree.md` (5-tier branching), `grading-rubric.md` (4-dim scoring).
> **Skill version**: 0.4.0

The dialectical template is the **output format** for every round. It is the ONLY format allowed for Step ① + Step ②. Improvised praise, free-form roast, or skipped sections are all bugs.

---

## Round Flow (one cycle)

```
[Question from Lx layer]
   ↓
[User answer]
   ↓
[Coach evaluates: 5-tier rubric (decision-tree.md §2) + 4-dim sub-criteria (grading-rubric.md §3)]
   ↓
Step ①: Dialectical evaluation (4 sections)
Step ②: Round summary            (5 sections, in fixed order)
   ↓
[One next question, or module-end condition]
```

**No freestyle.** Step ① + Step ② must follow these templates exactly.

---

## Step ① — Dialectical Evaluation

Four sections, in this order:

```
### Step ① — Dialectical Evaluation

**① 得分 [5-tier]**: <tier name — 未答 / 含糊 / 合理 / 很强 / 极强>
   <1-line reason for this tier>

**② 命中**: <what the user got right, anchored to JD clauses or ★ 补充项>

**③ 偏差**: <what the user got wrong or missed, anchored to JD clauses or ★ 补充项>

**④ 模式**: <pattern observation — what this answer reveals about the user's thinking style, e.g.
             "用户在概念层很扎实，但缺 runtime 视角",
             "用户喜欢引用理论但落地有困难",
             "用户在 security 维度系统性低估风险">
```

### ① 得分: tier selection

Tier is decided by `decision-tree.md` §2. Reference:

- **未答** — user said nothing, said "我不知道", or off-topic.
- **含糊** — gave an answer but missing key elements; partial understanding.
- **合理** — covers the core, even if shallow.
- **很强** — covers the core + edge cases + non-obvious considerations.
- **极强** — covers the above AND articulates tradeoffs the coach didn't expect.

The tier drives branching (see `decision-tree.md` §2):

- `未答` → hint level 1 (auto, in v0.4)
- `含糊` → repeat layer, do NOT advance
- `合理` → advance one layer
- `很强` → advance two layers
- `极强` → advance three layers

### ② 命中: what's correct

Cite specific sub-criteria from `grading-rubric.md` §3. Examples:

- "命中 Design.Concept map [JD §1.1] — you correctly named state, tool, agent as the three primitives."
- "命中 Adversarial.Prompt injection [JD §4.1] — you identified 3 attack vectors."
- "命中 ★ 补充项: KV cache as a state layer (no JD anchor — surfaced by the skill)."

### ③ 偏差: what's wrong or missing

Cite specific sub-criteria that the user missed or got wrong. Examples:

- "漏 Design.Tool boundary [JD §1.3] — you didn't define what shape the tool returns."
- "错 Runtime.Ordering [JD §3.2] — you assumed tool calls are always serialized; they aren't."
- "偏 Adversarial.Jailbreak [JD §4.4] — you conflated prompt injection with jailbreak; they're different attack surfaces."

### ④ 模式: pattern observation

This is the **most valuable** section. It abstracts the answer into a pattern the user can recognize in their future answers.

Pattern types to look for:

- **概念扎实 / runtime 缺** — knows what things are, doesn't know how they execute.
- **架构清晰 / tradeoff 模糊** — can draw boxes, can't compare them.
- **happy path 思维** — designs for success, not for failure.
- **过度工程 / 过度抽象** — adds indirection that doesn't pay off.
- **缺 cost 视角** — never reasons about token / latency / ops cost.
- **理想化假设** — assumes "the LLM is correct" or "the tool returns what it should".
- **混层** — answers L1 with L5 content (talks about prod cost when asked about state model).

Patterns should be **specific to this answer**, not generic. "你需要多练习" is useless. "你在 L2 架构题里总是把 tool error 当 throw 而不是 domain error" is useful.

---

## Step ② — Round Summary

Five sections, **in this fixed order** (v0.4 NEW: cross-module hook is mandatory, no longer optional):

```
### Step ② — Round Summary

**① 关键点**: <the single most important takeaway from this round, in 1 sentence>

**② 5分刻度**:
   - 你的回答在 <dim> 上接近 <N>/<M>。
   - 如果再加 <sub-criterion>，可以到 <N+1>。

**③ 补一刀**: <one sentence — what to add to push from 合理→很强 or 很强→极强>

**④ Cross-module 钩子** (v0.4 NEW, mandatory): <what other module this answer touches, or "无 — 这道题只属于 <module>">

**⑤ 下一方向**: <ONE question to ask next, or "→ 进入 L4 Engineering 层">
```

### ① 关键点: the takeaway

One sentence, no more. This is the **memory hook** — what the user should remember in 6 months.

Examples:
- "Tool error 不是 exception，是 domain event。"
- "Prompt injection 和 jailbreak 是不同的攻击面，mitigation 不一样。"
- "Cost DoS 是一种 adversarial input 设计，不只是 production optimization。"

### ② 5分刻度: positioning

Tells the user where they are on the dim's N-sub-criteria scale, and what 1 more sub-criterion would tip them up.

Examples:

- "Design: 4/5 (你命中 4/5 sub-criteria：concept map / state model / tool boundary / failure modes)。再加 agent split，可以到 5/5。"
- "Runtime: 2/4 (命中 concurrency / ordering，缺 error propagation / latency)。"
- "Adversarial: 1/5 (只命中 cost DoS，漏 prompt injection / tool abuse / deadlock / jailbreak)。"

### ③ 补一刀: what would push it up

One sentence — the smallest, most specific improvement.

Examples:
- "把 tool error 描述成 domain event，并指出 agent 需要 3 种处理策略 (ignore / retry / escalate)。"
- "举一个具体的 KV cache invalidation 场景：tool 修改了 50 个文件后，cache 是否需要刷新？"
- "区分 prompt injection (input → instruction 混淆) vs jailbreak (instruction 本身的对抗)，不要混为一谈。"

### ④ Cross-module 钩子: pattern across modules (v0.4 NEW)

Mandatory in v0.4. v0.3 had this as optional.

The point: when the user mentions a concept that belongs to another module, name it explicitly so the user can connect the dots.

Examples:
- "你提到了 KV cache invalidation on tool result — 这正是 context_engineering 模块 L4 的话题。在那里你会学到 cache 是 state layer 的一种。"
- "你担心 tool 输出污染 prompt — 这跟 multi_agent 模块 L5 讲的 cross-agent injection 是同一个机制。"
- "你在 cost 维度的答案和 memory 模块 L3 答的很像 — 说明你在 cost 视角上有系统性 gap。"

If the answer really is local to this module only, write:

- "无 — 这道题只属于 tool_use。"

The coach MUST NOT invent cross-module hooks just to fill the section. "无" is a valid answer.

This data is logged to progress.md as `cross_module_hooks` in the Session History entry. See `PROGRESS-FORMAT.md` §"Session History Log".

### ⑤ 下一方向: where to go next

**This is the v0.4 FIX**: in v0.3, this section often telegraphed the next question ("next I'll ask you about X"). That spoiled the drill — the user could pre-think and game the format.

In v0.4, this section gives a **direction**, not a question. Examples:

- "→ 进入 L4 Engineering 层 (tool contract 设计)" — not "下一题会问你 tool schema 应该怎么定义".
- "→ 留在 L2 Architecture 层 (state model 补完)" — not "我会再问一遍 state model".
- "→ 跳到 L5 Adversarial 层 (你刚说了 tool abuse，但 adversarial 其他 sub-criteria 还没探)" — not "我会让你举例 tool 被注入的场景".

The actual next question is asked **after** Step ②, in a separate paragraph (not inside Step ②).

---

## Strict Order of Output

The full round output, in order:

1. `[User answered]`
2. `### Step ① — Dialectical Evaluation`
3. `### Step ② — Round Summary`
4. `[One new question, OR module-end condition detected]`

**Nothing else.** No preamble, no "good answer", no emoji-only reactions, no "let me think...".

The user can interrupt at any point with a slash command (`/interview-coach hint 2`, `/interview-coach explain`). When that happens:

- If mid-Step-① or mid-Step-②: complete the current section, then handle the slash command.
- If mid-question (after Step ② but before the next question): handle the slash command immediately.

---

## Anti-Patterns to Reject

### ❌ "Great answer!"

Improvised praise has no place in the dialectical template. If the answer is great, the tier says `极强` and Step ②-① says the takeaway. Praise is implicit in the structure, not spelled out.

### ❌ "I think you might want to consider..."

Soft hedging is banned. The dialectical template is direct: "你漏了 X", "你错了 Y", "你的回答命中 Z". No "perhaps", "maybe", "you could consider".

Exception: when the user explicitly asks for `/interview-coach hint N`, the hint itself can be softer (that's its job).

### ❌ Step ②-⑤ "我会问..."

Spoiling the next question. v0.3 had this. v0.4 fixed it.

### ❌ Skipping sections

All 4 sections in Step ① and all 5 sections in Step ② are mandatory. Skipping ②-④ "cross-module 钩子" because "this round doesn't have one" — no, write "无 — 这道题只属于 <module>".

### ❌ Multiple questions in Step ②-⑤

ONE direction, ONE eventual question. Never two. Never "let me ask you X or Y?".

---

## Worked Example

```
[Question from L2 Architecture layer — agentic_loop module]
Q: "在你的 agent loop 里，state 存在哪里？为什么放那里？"

[User answer]
A: "State 放在 prompt 里，每次重新拼装。这样简单，不用额外的存储。"

### Step ① — Dialectical Evaluation

**① 得分 [5-tier]**: 合理
   你说出了 state 的存储位置，并给出了理由 (简单)，但没有讨论 trade-off (成本 / 可恢复性 / 跨 session 持久化)。

**② 命中**: Design.State model [JD §1.2] — 你识别出 "state 在 prompt 里" 是一种合法选择。Runtime.Concurrency [JD §3.1] — 你隐含地承认了 prompt 是无状态的。

**③ 偏差**: Design.Tool boundary [JD §1.3] — 你没区分 in-prompt state (一次性) vs persistent state (跨 turn / 跨 session)。
   Design.Failure modes [JD §1.5] — 你没考虑 prompt size 爆炸或 token limit。
   Runtime.Latency budget [JD §3.4] — 你没考虑每次拼装 prompt 的 cost。

**④ 模式**: 概念层清晰 (知道 state 在 prompt 里)，但缺 runtime 视角 (没问 cost / size / persistence)。
   你倾向于 "最简单解"，这通常是好的，但需要明确 "简单" 的代价是什么。

### Step ② — Round Summary

**① 关键点**: "State in prompt" 是一种选择，不是默认；它的代价是 cost + size + 不持久。

**② 5分刻度**:
   Design: 3/5 (命中 concept map / state model / tool boundary 部分，缺 tool boundary 完整 / failure modes / agent split)。
   再加 failure modes (prompt size 爆炸 / token limit / cross-session 持久化)，可以到 4/5。

**③ 补一刀**: 列出 3 种 "state 不能放 prompt" 的场景：跨 session 的偏好、超过 32k token 的大型 task、跨多 agent 共享的事实。

**④ Cross-module 钩子**: 你提到的 "拼装 prompt" 正是 context_engineering 模块 L3 的话题 — 那里的 "context window management" 是同样的问题在另一个视角下的解法。

**⑤ 下一方向**: → 进入 L3 Engineering 层 (state 的边界 + tool 契约)

[L2 Architecture complete. L3 Engineering next.]
Q (L3): "如果用户的 task 需要保留 100 turn 的对话历史，你的 state 方案怎么办？"
```

---

## What Changed in v0.4

| Section | v0.3 | v0.4 |
|---------|------|------|
| Step ②-① 关键点 | Optional, often vague | Mandatory, 1-sentence memory hook |
| Step ②-② 5分刻度 | Vague (3/5 之类的) | Sub-criteria-level (N/M) with promotion path |
| Step ②-③ 补一刀 | Often skipped | Mandatory, smallest-most-specific improvement |
| Step ②-④ Cross-module | Optional, frequently skipped | Mandatory, "无" is valid but must be explicit |
| Step ②-⑤ 下一方向 | Spoiled next question | Direction only, no telegraphing |
| Overall tone | Sometimes hedged | Direct, no "perhaps" / "you could consider" |