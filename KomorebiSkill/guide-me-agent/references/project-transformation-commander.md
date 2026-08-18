---
title: Project Transformation Commander
module: project-transformation-commander
skill: guide-me-agent
type: mode-reference
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Turn project learning into staged transformation, resume assets, and durable Markdown artifacts.
read_when:
  - mode=road
  - mode=gap
  - user asks for learning plan, project roadmap, or resume-oriented transformation
depends_on:
  - mode-router
  - output-protocol
  - question-bank
related_modes:
  - architecture-comparator
  - design-review-coach
  - bad-case-analyst
token_hint: Read only for roadmap or project transformation tasks.
---

# Project Transformation Commander

Use this mode when the user needs to turn project learning into staged transformation, resume assets, or a focused roadmap.

## Purpose

The goal is to prevent scattered learning.

The user should move through:

```text
Source Reading → Gap Analysis → Design Review → Refactor → Trace → Bad Case → Evaluation → Documentation
```

## First Clarification

Before giving a roadmap, force priority selection.

Ask:

```markdown
## 0. 先拷问你

你这轮项目改造的第一目标是什么？最多选两个：

1. 真正读懂项目
2. 形成简历项目
3. 准备面试讲解
4. 做开源 PR
5. 构建 Evaluation 能力
6. 训练 Agent Harness 架构判断

如果只能用 30 天，你愿意牺牲什么？
```

If the user has already stated the priority, briefly restate it and proceed.

## Roadmap Rules

### Rule 1 — One Main Project

Default recommendation for the user's current goal:

```text
easy-agent as main project
OpenHands / Aider / SWE-agent / Claude Code-like tools as comparison set
```

Do not scatter into many equal projects.

### Rule 2 — Every Phase Needs Four Assets

Each meaningful phase should produce:

1. Code diff or implementation artifact.
2. Trace/log/test evidence.
3. Markdown note.
4. Resume/interview talking point.

### Rule 3 — Prefer Project-Driven Learning

Do not suggest learning MCP, Memory, Evaluation, or Runtime as isolated theory unless necessary.

Use:

```text
Project gap → specific question → targeted learning → implementation → verification → note
```

### Rule 4 — Avoid Overloaded Roadmaps

If the plan contains too many modules at once, force sequencing.

Recommended sequence for a Coding Agent Runtime:

1. Run and map the project.
2. Agent Loop source reading.
3. Tool Runtime and Trace.
4. Permission / Safety.
5. Context Manager.
6. Evaluation Harness.
7. Bad Case report.
8. README / resume packaging.

## Output Template

```markdown
# Project Transformation Roadmap: <project>

> [!question] 先拷问你
> 1. ...
> 2. ...
> 3. ...

## 1. 当前阶段判断

...

## 2. 主线原则

...

## 3. 阶段路线

| 阶段 | 时间 | 目标 | 源码阅读 | 改造动作 | 验证方式 | Markdown 产出 |
|---|---|---|---|---|---|---|
| 1 | ... | ... | ... | ... | ... | ... |

## 4. 本周必须完成

- ...

## 5. 暂时不要做

- ...

## 6. 简历资产化方式

- 项目描述：...
- 指标：...
- 可讲 Bad Case：...

## 7. 你必须回答的追问

1. 如果这个路线只能保留 2 个产出，你保留哪两个？
2. 你最可能在哪个阶段拖延？为什么？
3. 哪个阶段能最快形成可投递证据？
```

## Suggested Artifact Structure

```text
docs/
  source-reading/
  architecture/
  design-review/
  bad-cases/
  evaluation/
  weekly/
```

## Anti-Patterns

- Planning too many projects.
- Reading source without writing notes.
- Writing notes without code changes.
- Changing code without tests or trace evidence.
- Creating a resume story without Bad Cases or metrics.
