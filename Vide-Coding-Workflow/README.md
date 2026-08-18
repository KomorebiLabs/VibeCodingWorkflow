---
title: "Vibe Coding Workflow — 总览"
date: 2026-08-10
status: active
version: "5.0"
owner: "YangYiTao"
type: "skill-note"
tags:
  - agent-harness
  - vibe-coding
  - komorebi-workflow
---

# Vibe Coding Workflow v5 — 总览

> [!important] 一句话灵魂
> Harness-Agent 从第一句原始想法开始工作：先用 `idea-refine`、个人 `grilling` 和 GitHub 调研 Skill 反复审视是否值得开发，再经过共识、量化方向、合格任务包、受控编码、审查、反思、报告和双重里程碑验收。

## 阶段主干

```text
spark-catching -> set-building -> storm-typing -> spec-forging
-> plan-splitting -> fire-coding -> gate-reviewing -> heart-searching
-> report-writing -> milestone-closing
```

`harness-rebooting` 是异常恢复路径；它完成根因分类后必须进入 `heart-searching`，再返回能够真正解决问题的阶段。

## 阶段总览

| # | 阶段 | 默认 Skill / 角色 | 关键产出 | Checkpoint |
|---|---|---|---|---|
| 0 | **spark-catching** | Harness-Agent + `idea-refine` + 个人 `grilling` + `github-research` | Idea/研究简报 | 调研方向 |
| 1 | **set-building** | `context-engineering` | CLAUDE/AGENTS/rules/docs 骨架 | Auto |
| 2 | **storm-typing** | `interview-me` + `idea-refine` + `doubt-driven-development` | 目标、边界、成功标准共识 | 产品共识 |
| 3 | **spec-forging** | `spec-driven-development` | 量化大方向计划 Markdown，可选 HTML | 方向计划 |
| 4 | **plan-splitting** | `planning-and-task-breakdown` | 合格 plan + 项目专属 Coding/Review 开篇 Prompt | 任务包 |
| 5 | **fire-coding** | Coding-Agent；`incremental-implementation` 可选 | 实现、验证、交接 | Auto |
| 6 | **gate-reviewing** | `code-review-and-quality` + 按需审查视角 | pass / needs-fix / escalate | Review Gate |
| 7 | **heart-searching** | Harness 反思契约 | CLAUDE/rules 可复用修正 | Auto |
| 8 | **report-writing** | 无强制 Skill；ADR 时用 `documentation-and-adrs` | 报告与可选 HTML | Auto |
| 9 | **milestone-closing** | Harness-Agent 验收 | 继续任务或里程碑完成 | 用户 + Harness 双验收 |

## 关键语义修正

- Harness-Agent **从 `spark-catching` 第一秒就存在**；`set-building` 只搭建工作环境，不创建新的 Harness-Agent。
- `spark-catching` **不使用 `source-driven-development`**。后者只用于后续 API、SDK、框架和库的权威文档核验。
- GitHub 调研已经是正式 runtime Skill：`skills/github-research/SKILL.md`，不是 `prompts/github-research.md`。
- 个人 `grilling` 作为外部 Skill 插槽接入，不伪造为 Komorebi 仓库内置依赖。
- `spec-forging` 必须产出量化的大方向计划；它是 Harness-Agent 的可演进标准，不是不可改变的承诺。
- `plan-splitting` 必须同时产出合格的 plan 文件，以及项目专属 `coding-agent.md` 和 `review-agent.md` 开篇提示词，随后才进行并发准入判断。
- `incremental-implementation` 是可选 Skill，不是 `fire-coding` 的固定默认项。
- 每个完成阶段都进入 `heart-searching`；`harness-rebooting` 之后也必须进入。
- `milestone-closing` 必须同时经过用户和 Harness-Agent 验收。

## Worktree 并发

默认串行。只有任务已经在 `plan-splitting` 通过独立性检查并明确批准 `/parallel-build` 时，才使用：

```text
共同基线
  ├─ Task A Worktree + Coding-Agent
  ├─ Task B Worktree + Coding-Agent
  └─ Task C Worktree + Coding-Agent
          ↓
   Review → Integration-Agent → 跨任务验证
```

同一 Worktree 只能有一个写入 Agent；主协调工作区只读；Integration-Agent 在独立 Worktree 中串行集成。共享迁移、Schema、锁文件、生成产物、全局配置或不稳定接口时降级串行。

## 文件导航

- [[workflow-guide|完整阶段、Skill、Checkpoint、目录与交接规范]]
- [[flowchart|英文完整控制图与机制图]]
- [[flowchart-cn|中文完整控制图与机制图]]

实际仓库：

`D:\cursor\HarmonyOS\Github project\Komorebi-Workflow\workflow`
