---
title: Mode Router
module: mode-router
skill: guide-me-agent
type: router
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Select the correct guide-me-agent mode from user intent or short alias.
read_when:
  - every guide-me-agent invocation
  - user uses a short alias such as src, arc, rev, road, bad, gap
token_hint: Read this first after SKILL.md; then read only the selected mode reference.
---

# Mode Router

This file defines how `/guide-me-agent` chooses a mode.

## Short Aliases

| Alias | Mode | Meaning |
|---|---|---|
| `src` | Source Reading Mentor | Read a file/function/module. |
| `arc` | Architecture Comparator | Compare architectures. |
| `rev` | Design Review Coach | Review refactor/design before coding. |
| `road` | Project Transformation Commander | Build learning/refactor roadmap. |
| `bad` | Bad Case Analyst | Analyze failure trace/log. |
| `gap` | Gap Analysis | Find project gaps and priorities. |

## Routing Rules

### Use `src` when

The user provides:

- A file path.
- A function/class/module name.
- A source excerpt.
- A request like “帮我读这个源码 / explain this file / 这个文件怎么理解”.

Reference: [[source-reading-mentor]].

### Use `arc` when

The user asks:

- “和 Claude Code 比怎么样？”
- “和 OpenHands / Aider / SWE-agent 比？”
- “这个项目架构缺什么？”
- “这个项目是不是生产级？”
- “当前架构和 Coding Agent Runtime 对齐吗？”

Reference: [[architecture-comparator]].

### Use `rev` when

The user says:

- “我准备重构...”
- “我想加 Tool Registry / Memory / Trace / Evaluation...”
- “这个设计怎么样？”
- “先帮我评审，不要直接写代码。”

Reference: [[design-review-coach]].

### Use `road` when

The user asks:

- “接下来怎么学？”
- “30 天怎么改造？”
- “怎么把它做成简历项目？”
- “学习路线怎么安排？”
- “项目主线怎么规划？”

Reference: [[project-transformation-commander]].

### Use `bad` when

The user provides:

- Trace.
- Logs.
- Failed test output.
- Agent execution failure.
- Tool call failure.
- Infinite loop symptom.
- “为什么这次 Agent 失败？”

Reference: [[bad-case-analyst]].

### Use `gap` when

The user asks for broad project diagnosis:

- “这个项目缺什么？”
- “第一步该改哪里？”
- “它离 Claude Code-like Runtime 差多少？”

Implementation:

- Combine [[architecture-comparator]] and [[project-transformation-commander]].
- Produce a prioritized P0/P1/P2 gap list.

## Ambiguous Requests

If the request fits multiple modes:

1. Prefer `rev` over `src` if the user mentions a proposed change.
2. Prefer `bad` if logs/traces/failures are present.
3. Prefer `road` if the user asks about time, phases, or learning plan.
4. Prefer `arc` if comparison words appear.
5. Otherwise use `src`.

## Response to Unknown Alias

If the user types an unknown short alias, reply with the valid aliases:

```text
可用简写：src / arc / rev / road / bad / gap
```
