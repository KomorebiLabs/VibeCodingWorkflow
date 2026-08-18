---
title: Generic Agent Engineer JD
team: Public-posting synthesis (not tied to any specific team)
version: 1.0.0
last_updated: 2026-07-11
note: "This is a built-in template shipped with the interview-coach skill. Users may copy and modify freely."
---

# Generic Agent Engineer JD — Public-Postings Synthesis

This JD synthesizes the most common capability bullets seen across public job postings for the following titles:

- LLM Engineer
- Agent Engineer
- AI Engineer (Agent Track)
- Applied AI Engineer
- Agent Infrastructure Engineer

It is **deliberately broader and less specific** than `deepseek_Harness_JD.md`, which targets DeepSeek's Harness team. Use this template when:

- You don't have a custom JD and want a reasonable baseline.
- You're interviewing across multiple companies and want a "lowest common denominator" anchor.
- You're an IC who wants to stress-test your general Agent engineering skills.

If you have a specific target JD, prefer that — scoring against a real JD is more reproducible than against this generic one.

---

## 岗位能力

These are the 8 capabilities used as primary scoring anchors.

### 1. LLM Fundamentals (weight 5)
- Token economics (cost per turn / per task at scale)
- Context window management (truncation, summarization, retrieval)
- KV cache mechanics (invalidation, prefix reuse)
- Prompt structure (system / user / tool / response separation)
- Streaming vs non-streaming considerations

### 2. Agent Architecture (weight 5)
- Agent loop design (think → act → observe → repeat)
- State machine modeling (states / transitions / guards)
- Single-agent vs multi-agent tradeoffs
- Tool boundary design (schema, error, versioning)
- Failure modes the architecture is meant to prevent

### 3. Tool Use & External I/O (weight 5)
- Tool protocol design (input schema, output schema, error schema)
- Tool selection strategies (function calling, embedding-based, planning-based)
- Tool sandboxing and permission boundaries
- Tool error handling (retry, fallback, escalate)
- Async / sync tool orchestration

### 4. Memory & Persistence (weight 4)
- Working memory vs episodic vs semantic
- Storage location tradeoffs (in-prompt / vector / SQL / KV)
- Retrieval ranking (recency / relevance / frequency / hybrid)
- Memory lifecycle (write / read / compress / expire)
- Cross-session vs cross-turn memory boundaries

### 5. Planning & Reasoning (weight 4)
- Task decomposition strategies
- Plan representation (data structures, persistence)
- Replanning and backtracking
- Plan validation (does the plan solve the goal?)
- Sub-goal generation and ordering

### 6. Production & Observability (weight 4)
- Cost modeling (per turn / per task / per month)
- Observability (what to log: inputs, outputs, intermediate reasoning, tool calls, errors)
- Scaling bottlenecks (LLM throughput / context length / tool latency)
- Reliability targets (uptime / SLO / graceful degradation)
- Ops and debugging (replay from logs alone)

### 7. Evaluation & Quality (weight 3)
- Offline eval (unit / integration / human / LLM-as-judge)
- Online monitoring and drift detection
- Ground truth sourcing (human-labeled / synthetic / programmatic)
- Eval pipeline reliability (reproducibility, cost, latency)
- Goodhart-resistance (eval-target alignment)

### 8. Adversarial Robustness (weight 3)
- Prompt injection mitigation
- Jailbreak resilience (system prompt hardening)
- Tool output injection (sandboxed untrusted data)
- Cost DoS (input-level token amplification)
- Memory poisoning (attacker-writable persistent state)

---

## 权重

Explicit weight mapping (also implicit from the order above, with weights = 5/5/5/4/4/4/3/3):

| Capability | Weight |
|------------|--------|
| 1. LLM Fundamentals | 5 |
| 2. Agent Architecture | 5 |
| 3. Tool Use & External I/O | 5 |
| 4. Memory & Persistence | 4 |
| 5. Planning & Reasoning | 4 |
| 6. Production & Observability | 4 |
| 7. Evaluation & Quality | 3 |
| 8. Adversarial Robustness | 3 |

Higher weight = stricter scoring. A `合理`-tier answer on a weight-5 capability counts less toward the module's overall pass than the same `合理` on a weight-3 capability.

---

## 加分项

Optional items that don't gate hire/no-hire but raise ceiling. The coach surfaces these via `★ 补充项` only if the user explicitly answers for them — they're not in the default question pool.

- Open-source Agent / LLM framework contributions
- Papers on Agent evaluation, tool use, or planning
- Production deployment experience (>6 months of live agent traffic)
- Multi-modal Agent work (vision / audio / code-execution agents)
- Cross-agent protocol design (MCP / A2A / custom)
- Cost engineering wins (>10x token reduction via caching / compression / routing)
- Teaching / mentoring track record

---

## 反模式

Negative signals. Each is a 1-point deduction on the matching dimension (per `grading-rubric.md`).

### Design 反模式
- "Happy path only" designs that ignore failure modes
- "Trust the LLM" assumptions without validation
- Confusing agent / state / prompt boundaries
- Indirection layers without payoff (premature abstraction)

### Runtime 反模式
- Tool calls always synchronous, no async orchestration
- No retry / fallback on tool errors (assumed 100% success)
- No idempotency consideration (re-running tasks produces different results)
- No latency budget awareness (assumes LLM is instant)

### Adversarial 反模式
- Conflates prompt injection with jailbreak
- Allows tool output to flow unfiltered into prompts
- Memory store writable by user input without validation
- No rate limiting / cost caps (cost-DoS-vulnerable)
- System prompt as the only defense layer

### Production 反模式
- "We'll add monitoring later" attitude
- No cost model (can't answer "what does 1M queries cost?")
- Logs only happy-path events, not errors
- No SLO / uptime target
- Tokens treated as "free"

---

## 运营

Production / ops expectations anchoring the Production dimension.

### Observability
- Logs every LLM call (input tokens, output tokens, latency, model version)
- Logs every tool call (input args, output, error)
- Tracks prompt cache hit rate
- Has at least one user-visible metric (success rate, task completion rate)

### Cost
- Has a token budget per turn / per task
- Tracks cost per session in dollars, not just tokens
- Has a strategy for cost spike detection

### Reliability
- Has graceful degradation when LLM API is down (cached responses / fallback model)
- Has retry logic with backoff and circuit breaker
- Has a strategy for context overflow (truncation / summarization / retrieval)

### Scaling
- Knows where the bottleneck is at 10x / 100x / 1000x scale
- Has considered context cache priming for common prefixes
- Has considered model upgrade path (when new model comes out)

---

## 补充项 ★

Items surfaced by the interview-coach skill that are NOT in any specific public posting but matter for a complete Agent engineering profile. These appear as `★ 补充项` in scoring and can be added to your personalized JD via the onboarding flow.

- ★ Multi-tenant isolation (prevent cross-session leakage in shared memory stores)
- ★ KV cache strategy under tool-induced context changes
- ★ Tool output schema versioning (when tools evolve, how does prompt stability hold?)
- ★ Failure-of-failure handling (what happens when the retry itself fails?)
- ★ Cost-DoS testing methodology (how do you verify your agent isn't vulnerable?)
- ★ Context overflow under adversarial long inputs (1M-token input with adversarial payload)
- ★ Cross-agent injection in multi-agent setups (agent A's output is agent B's untrusted input)
- ★ Eval drift detection (offline improving while online degrading)

---

## How This Template Differs from `deepseek_Harness_JD.md`

| Aspect | deepseek_Harness_JD.md | generic_Agent_Engineer_JD.md |
|--------|------------------------|------------------------------|
| Target role | DeepSeek Harness team (specific) | Any Agent Engineer role (broad) |
| Source | Single team's actual JD | Synthesis of many public postings |
| Capabilities count | 4 directions × 8-9 bullets each | 8 capabilities × 5 bullets each |
| Specificity | High (mentions Skills / MCP / Subagent / Multi-Agent by name) | Medium (mentions concepts, not specific products) |
| Use when | You want to interview for DeepSeek specifically | You want a generic baseline or interview at multiple places |
| Default depth | 5 | 5 |

If you're not sure which to pick during onboarding, the skill defaults to `deepseek_Harness_JD.md` if it exists in your project, otherwise prompts you to choose. This file is the "(2) Generic Agent Engineer JD" option in `references/jd-loading.md` §2.