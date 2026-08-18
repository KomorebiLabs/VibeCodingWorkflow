---
title: Output Protocol
module: output-protocol
skill: guide-me-agent
type: protocol
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Define how guide-me-agent writes Obsidian-friendly Markdown artifacts instead of chat-only answers.
read_when:
  - substantial analysis should be written to a Markdown file
  - user provides an output path
  - creating source-reading, architecture, design-review, bad-case, or evaluation notes
token_hint: Read only when writing or updating Markdown artifacts.
---

# Output Protocol

This skill should prefer durable Markdown artifacts over chat-only explanations when the analysis is substantial.

## Default Rule

If the answer is more than a short clarification, ask or infer whether to write a Markdown note.

If the user explicitly provides an output path, write to that path.

If the user does not provide a path but the project has a docs structure, suggest a path such as:

```text
docs/source-reading/<module>.md
docs/architecture/<comparison>.md
docs/design-review/<proposal>.md
docs/bad-cases/<case>.md
docs/evaluation/<report>.md
```

## Obsidian-Friendly Markdown

When creating a standalone note, include frontmatter:

```yaml
---
title: <title>
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: growing
tags:
  - agent-harness/source-reading
  - agent-harness/runtime
---
```

Use:

- Wikilinks for internal notes.
- Standard Markdown links for external URLs.
- Callouts for key warnings, tips, tasks, and conclusions.
- Mermaid diagrams when they clarify architecture.
- Tables for module boundaries, input/output, priority, and failure evidence.

## Recommended Note Sections

### Source Reading Note

```markdown
---
title: Source Reading - <module>
status: growing
tags:
  - agent-harness/source-reading
---

# Source Reading - <module>

> [!question] 先拷问你
> ...

## 架构定位

## 依赖关系

## 输入、输出、副作用

## 主控制流

## 设计风险

## 可观测性 / 评测钩子

## 追问与复述
```

### Architecture Note

```markdown
---
title: Architecture Comparison - <A> vs <B>
status: growing
tags:
  - agent-harness/architecture
---

# Architecture Comparison - <A> vs <B>

## 总体判断

## 对照矩阵

## 教学简化 vs 真实缺口

## P0 / P1 / P2 改造优先级

## 暂时不该做

## 追问
```

### Design Review Note

```markdown
---
title: Design Review - <proposal>
status: growing
tags:
  - agent-harness/design-review
---

# Design Review - <proposal>

## 设计结论

## 模块边界

## MVP

## Evaluation / Trace 影响

## 风险

## 验证方式

## 追问
```

### Bad Case Note

```markdown
---
title: Bad Case - <case>
status: growing
tags:
  - agent-harness/bad-case
---

# Bad Case - <case>

## 失败分类

## 证据

## 根因链路

## 修复层级

## Evaluation Task

## 防回归策略
```

## Chat Summary After Writing File

After writing a note, keep chat response short:

```text
已写入：<path>
核心结论：...
下一步建议：...
```

Do not paste the entire file again unless the user asks.

## File Safety

Before overwriting an existing non-empty file, read it first and preserve user edits unless the user explicitly requests replacement.
