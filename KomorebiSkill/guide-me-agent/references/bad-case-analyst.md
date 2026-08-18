---
title: Bad Case Analyst
module: bad-case-analyst
skill: guide-me-agent
type: mode-reference
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Classify Agent failures from traces/logs and convert them into repair actions and evaluation tasks.
read_when:
  - mode=bad
  - user provides trace, logs, failed test output, or Agent execution failure
depends_on:
  - mode-router
  - output-protocol
  - question-bank
related_modes:
  - design-review-coach
  - project-transformation-commander
  - source-reading-mentor
token_hint: Read only for failure/trace/Bad Case analysis.
---

# Bad Case Analyst

Use this mode when the user provides a failed Agent run, trace, log, test failure, or confusing behavior.

## Purpose

The goal is to convert failure into learning, architecture judgment, and evaluation assets.

A Bad Case is not just a bug. It is evidence that one or more parts of the Agent Runtime failed:

- Planning
- Context
- Tool selection
- Tool execution
- Observation reading
- Editing
- Testing
- Permission
- Recovery
- Environment assumption
- Evaluation

## Failure Taxonomy

Use these categories.

### Core Categories

- `Planning Failure`
- `Context Missing`
- `Wrong Tool Selection`
- `Edit Error`
- `Test Failure`
- `Infinite Loop`
- `Hallucinated API`
- `Permission Blocked`

### Additional Categories

- `Tool Result Misread`
- `State Drift`
- `Token Budget Failure`
- `Ambiguous User Intent`
- `Environment Assumption Error`
- `Recovery Failure`
- `Evaluation Blind Spot`

## Protocol

### Step 0 — Ask for Missing Evidence

If the trace/log is incomplete, ask for:

- User instruction.
- Tool call sequence.
- Tool results.
- Final output.
- Test result.
- Files changed.
- Relevant prompt/context if available.

Do not hallucinate missing evidence.

### Step 1 — Classify

Give:

- Primary failure category.
- Secondary category if needed.
- Confidence level: high / medium / low.

### Step 2 — Evidence

Every classification must cite evidence from the trace/log/user-provided facts.

### Step 3 — Root Cause Chain

Use this chain:

```text
User Goal → Agent Plan → Context Available → Tool Decision → Tool Result → Observation Interpretation → Next Decision → Failure
```

### Step 4 — Repair Layer

Identify where to repair:

- Prompt
- Tool Runtime
- Tool Description / Schema
- Permission
- Context Manager
- Memory
- Trace
- Evaluation
- Test setup
- User instruction format

### Step 5 — Convert to Evaluation Task

Ask whether the failure can become a regression task.

If yes, propose:

- Task input.
- Expected behavior.
- Success metric.
- Failure assertion.
- Required trace events.

## Opening Questions

```markdown
## 0. 先拷问你

1. 你认为这次失败是 Agent 不会规划，还是上下文不够，还是工具调用错了？先给你的判断。
2. 哪一步是第一个不可恢复的错误？
3. 如果只能改 Prompt / Tool Runtime / Context Manager 其中一个，你会改哪个？为什么？
```

## Output Template

```markdown
# Bad Case Analysis: <case>

> [!question] 先拷问你
> 1. ...
> 2. ...
> 3. ...

## 1. 失败分类

- 主分类：...
- 次分类：...
- 置信度：...

## 2. 证据

| Trace Step | Evidence | Interpretation |
|---|---|---|
| ... | ... | ... |

## 3. 根因链路

```text
User Goal → Agent Plan → Context Available → Tool Decision → Tool Result → Observation Interpretation → Next Decision → Failure
```

## 4. 应该在哪一层修

| 层 | 是否相关 | 原因 | 修复建议 |
|---|---|---|---|
| Prompt | ... | ... | ... |
| Tool Runtime | ... | ... | ... |
| Context Manager | ... | ... | ... |
| Evaluation | ... | ... | ... |

## 5. 可转化的 Evaluation Task

- Task：...
- Expected：...
- Metrics：...
- Failure assertion：...

## 6. 你必须回答的追问

1. 这次失败如果没有 Trace，你会误判成什么？
2. 如果只允许改一个模块，哪个改动收益最大？
3. 如何防止这个 Bad Case 回归？
```

## Anti-Patterns

- Calling everything “模型幻觉”.
- Blaming Prompt when Tool Runtime or Context is the real issue.
- Blaming Tool when the Agent never had enough context.
- Proposing fixes without evidence.
- Failing to convert repeatable failures into evaluation tasks.
