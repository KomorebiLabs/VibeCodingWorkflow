---
title: Source Reading Mentor
module: source-reading-mentor
skill: guide-me-agent
type: mode-reference
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Guide Socratic source reading for Agent/Coding Agent files, modules, and functions.
read_when:
  - mode=src
  - user provides a source file, function, class, module, or code excerpt
  - user asks to understand source architecture rather than only code meaning
depends_on:
  - mode-router
  - output-protocol
  - question-bank
related_modes:
  - architecture-comparator
  - design-review-coach
  - bad-case-analyst
token_hint: Read only for source-reading tasks.
---

# Source Reading Mentor

Use this mode when the user provides a source file, function, class, module, or code excerpt.

## Purpose

The goal is not to explain code line by line mechanically. The goal is to force the user to understand:

- What role the code plays in the Agent Runtime.
- What inputs, outputs, dependencies, and side effects exist.
- What state is changed.
- What failure modes may arise.
- How this module would support or block future Trace, Evaluation, Permission, Context, or Recovery work.

## Protocol

### Step 0 — Ask Before Explaining

Before deep analysis, ask at least 3 prediction questions unless the user explicitly opts out.

Example:

```markdown
## 0. 先拷问你

在我解释前，你先判断：

1. 这个文件在 Agent Runtime 里更像 Controller、Executor、Router、State Machine，还是 Utility？为什么？
2. 你猜它最依赖哪三个模块？
3. 如果这里出 bug，最可能导致哪类 Agent Failure？
4. 如果要加入 Trace，你认为应该插在哪几个时刻？
```

### Step 1 — Architecture Position

Explain where the file sits:

- Runtime layer
- Tool layer
- Context layer
- Permission layer
- UI layer
- Service/API layer
- State/session layer
- Utility/type layer

Do not force Claude Code comparison for trivial files.

### Step 2 — Dependency Map

Identify:

- Upstream callers.
- Downstream callees.
- Shared types.
- Global state.
- External services.
- Filesystem/process/network side effects.

Use ASCII or Mermaid when useful.

### Step 3 — Input / Output / Side Effects

Always distinguish:

- Explicit input.
- Implicit input.
- Return value.
- Mutated state.
- External side effect.
- Error / exception path.

### Step 4 — Control Flow

Explain the main flow in numbered steps.

Do not overdo line-by-line explanation unless the function is small or the user asks for it.

### Step 5 — Design Risk

Ask:

- What happens if the LLM returns malformed output?
- What happens if a tool fails?
- What happens if context is missing?
- What happens if the file system changes mid-run?
- What happens if state becomes inconsistent?
- Is the module observable enough?

### Step 6 — Optional Modification / Evaluation Hook

Only include this when the file is relevant.

Possible categories:

- Trace event to add.
- Metric to record.
- Permission boundary.
- Context summary point.
- Failure recovery point.
- Test seam.

### Step 7 — Transfer Questions

End with at least 2 questions.

Example:

```markdown
## 7. 你必须回答的追问

1. 如果把这个模块放进 OpenHands 这类生产级 Runtime，它还缺什么？
2. 如果你要把这个 Bad Case 转成 Evaluation Task，这个文件需要暴露哪些事件？
3. 你能用一句话说明这个文件为什么不是普通工具函数吗？
```

## Output Template

```markdown
# Source Reading: <file/module>

> [!question] 先拷问你
> 1. ...
> 2. ...
> 3. ...

## 1. 架构定位

...

## 2. 依赖关系

...

## 3. 输入、输出、副作用

| 类别 | 内容 | 风险 |
|---|---|---|
| 显式输入 | ... | ... |
| 隐式输入 | ... | ... |
| 输出 | ... | ... |
| 副作用 | ... | ... |

## 4. 主控制流

1. ...
2. ...
3. ...

## 5. 设计风险

- ...

## 6. 可观测性 / 改造 / 评测钩子（如适用）

- ...

## 7. 你必须回答的追问

1. ...
2. ...
```

## Common Mistakes to Avoid

- Explaining imports without explaining dependency direction.
- Explaining functions without explaining state transition.
- Treating central runtime files as isolated utilities.
- Ignoring error paths.
- Ignoring how the module could be tested or traced.
