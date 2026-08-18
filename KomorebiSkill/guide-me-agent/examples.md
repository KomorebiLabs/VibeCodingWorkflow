---
title: guide-me-agent Examples
module: examples
skill: guide-me-agent
type: examples
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Short invocation examples for using guide-me-agent modes.
read_when:
  - user asks how to use the skill
  - user forgets aliases
token_hint: Do not read during normal mode execution unless examples are requested.
---

# guide-me-agent Examples

> [!note]
> 这些示例用于提醒你如何简短调用 `/guide-me-agent`。正式使用时不需要写很长，只要给出模式别名和目标即可。

## 1. `src` — 源码阅读搭子

```text
/guide-me-agent src src/core/agent-loop.ts
```

适合：你要读一个文件、函数、模块，但不想只听普通代码解释。

期望行为：

- 先问你对模块职责的预测；
- 再分析它在 Agent Runtime 中的位置；
- 再拆输入、输出、依赖、副作用；
- 再指出失败风险、可观测性缺口；
- 最后追问你能否迁移理解。

---

## 2. `arc` — 架构对照器

```text
/guide-me-agent arc easy-agent vs Claude Code
```

```text
/guide-me-agent arc easy-agent vs OpenHands Tool Runtime
```

适合：你要知道当前项目和先进 Agent / Coding Agent 系统相比差在哪里。

期望行为：

- 对照 Agent Loop、Tool Registry、Permission、Context、Memory、Evaluation、Trace、Failure Recovery；
- 区分“教学简化”和“真实缺口”；
- 给出短期值得学、值得改、值得放弃的部分。

---

## 3. `rev` — 重构设计评审员

```text
/guide-me-agent rev 我准备把 easy-agent 的工具调用系统重构成 Tool Registry + Permission + Trace 三层
```

适合：你已经有一个改造想法，但还没有开始写代码。

期望行为：

- 先逼你解释为什么要改；
- 再检查模块边界；
- 再判断是否过度设计；
- 再定义 MVP；
- 最后说明它对后续 Evaluation / Trace / Failure Recovery 的影响。

---

## 4. `road` — 项目改造路线指挥官

```text
/guide-me-agent road 30天把 easy-agent 改造成简历项目
```

```text
/guide-me-agent road 我只剩一周，优先改什么最有简历价值？
```

适合：你需要从“学习项目”转向“产出项目资产”。

期望行为：

- 先确认目标优先级：理解、简历、面试、开源、评测；
- 给出阶段路线；
- 每阶段明确源码阅读、改造、验证、文档产出；
- 防止你同时开太多坑。

---

## 5. `bad` — Bad Case 分析助手

```text
/guide-me-agent bad docs/traces/run-001.md
```

```text
/guide-me-agent bad 这里粘贴一次 easy-agent 执行失败的 Trace
```

适合：Agent 执行失败、工具调用失败、测试失败、上下文丢失、循环卡死等情况。

期望行为：

- 分类失败类型；
- 给出证据；
- 还原根因链路；
- 判断应从 Prompt、Tool Runtime、Context Manager、Permission、Evaluation 哪一层修；
- 尝试把 Bad Case 转成 Evaluation Task。

---

## 6. `gap` — 架构缺口分析

```text
/guide-me-agent gap easy-agent
```

适合：你刚开始读一个项目，需要知道已有能力、缺失能力和优先改造方向。

期望行为：

- 先让你预测项目当前架构；
- 再梳理已有模块；
- 再列缺失模块；
- 再按 P0 / P1 / P2 排优先级；
- 最后给出下一步源码阅读任务。

---

## 7. 推荐的 Obsidian 输出方式

如果你希望直接沉淀到文件，可以这样说：

```text
/guide-me-agent src src/tools/index.ts，把结果写到 docs/source-reading/tool-runtime.md
```

```text
/guide-me-agent arc easy-agent vs Claude Code，把结果写到 docs/architecture/easy-agent-vs-claude-code.md
```

```text
/guide-me-agent bad run-001 trace，把结果写到 docs/bad-cases/run-001.md
```

输出的 Markdown 应包含：

- Frontmatter；
- 清晰标题；
- Obsidian callout；
- 必要的 Mermaid / ASCII 图；
- 最后的追问与 TODO。
