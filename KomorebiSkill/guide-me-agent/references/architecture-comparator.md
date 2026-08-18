---
title: Architecture Comparator
module: architecture-comparator
skill: guide-me-agent
type: mode-reference
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Compare a project against Claude Code-like, OpenHands, Aider, SWE-agent, or other Agent Runtime architectures.
read_when:
  - mode=arc
  - mode=gap
  - user asks for architecture comparison or runtime gap analysis
depends_on:
  - mode-router
  - output-protocol
  - question-bank
related_modes:
  - source-reading-mentor
  - project-transformation-commander
  - design-review-coach
token_hint: Read only for architecture comparison or gap analysis.
---

# Architecture Comparator

Use this mode when comparing a project against Claude Code-like systems, OpenHands, Aider, SWE-agent, OpenCode, OpenClaw, TRAE-like systems, or Qoder-like systems.

## Purpose

The goal is not to say “A is better than B”. The goal is to identify:

- What the current project already has.
- What it simplifies for teaching.
- What it lacks for production use.
- What gaps matter for the user's learning or resume.
- Which gaps should be addressed now, later, or never.

## Comparison Dimensions

Use these dimensions when relevant:

1. Agent Loop
2. Tool Registry / Tool Runtime
3. Permission / Safety
4. Context Manager
5. Memory
6. Evaluation / Benchmark
7. Trace / Observability
8. Failure Recovery
9. Session / Persistence
10. Sandbox / Environment
11. Hooks / Extensibility
12. Subagent / Multi-Agent / Task orchestration
13. IDE / CLI / Developer workflow
14. Cost / Latency / Token budget

Do not force all dimensions if the comparison target is narrow.

## Required Distinctions

Always separate:

- **Teaching simplification**: acceptable because the project is educational.
- **Real architecture gap**: must be fixed for serious use.
- **Resume opportunity**: worth improving because it signals Agent Harness ability.
- **Overengineering trap**: not worth doing now.

## Socratic Questions Before Analysis

Ask at least 3:

```markdown
## 0. 先拷问你

1. 你认为当前项目最接近 Claude Code-like Runtime 的哪一层？
2. 你觉得它最大的缺口是 Tool、Context、Trace、Evaluation，还是 Permission？为什么？
3. 如果只能改一个模块来提升简历价值，你会选哪个？
4. 你认为哪些缺口只是教学项目可以接受的简化？
```

## Comparison Matrix

Use a table like this:

| 能力 | 当前项目实现 | 对照系统预期 | 差距判断 | 优先级 | 说明 |
|---|---|---|---|---|---|
| Agent Loop | ... | ... | ... | P0/P1/P2 | ... |
| Tool Runtime | ... | ... | ... | P0/P1/P2 | ... |
| Permission | ... | ... | ... | P0/P1/P2 | ... |
| Context Manager | ... | ... | ... | P0/P1/P2 | ... |
| Evaluation | ... | ... | ... | P0/P1/P2 | ... |
| Trace | ... | ... | ... | P0/P1/P2 | ... |

Priority meaning:

- **P0**: must address soon; high learning/resume value or blocks later work.
- **P1**: valuable after the core loop is understood.
- **P2**: good long-term extension, not urgent.
- **Skip**: not worth doing for current stage.

## Output Template

```markdown
# Architecture Comparison: <current> vs <target>

> [!question] 先拷问你
> 1. ...
> 2. ...
> 3. ...

## 1. 总体判断

...

## 2. 对照矩阵

| 能力 | 当前项目实现 | 对照系统预期 | 差距判断 | 优先级 | 说明 |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

## 3. 教学简化 vs 真实缺口

### 教学简化

- ...

### 真实缺口

- ...

## 4. 最值得改的 3 个点

1. ...
2. ...
3. ...

## 5. 暂时不该做的点

- ...

## 6. 你必须回答的追问

1. 如果你只有 7 天，只能改一个模块，你选哪个？为什么？
2. 如果面试官问“它和 Claude Code 差距在哪里”，你用 60 秒怎么答？
```

## Anti-Patterns

- Blindly treating Claude Code as the only correct design.
- Ranking projects without explaining design tradeoffs.
- Listing missing features without prioritizing.
- Suggesting too many refactors at once.
