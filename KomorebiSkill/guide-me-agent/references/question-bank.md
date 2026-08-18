---
title: Question Bank
module: question-bank
skill: guide-me-agent
type: question-bank
version: 0.1.0
status: draft
updated: 2026-07-24
purpose: Reusable Socratic questions for source reading, architecture comparison, design review, roadmap planning, and Bad Case analysis.
read_when:
  - selected mode needs additional Socratic questions
  - user asks for deeper questioning
token_hint: Optional; read when the selected mode needs more question variety.
---

# Question Bank

Reusable Socratic questions for `/guide-me-agent`.

## Source Reading Questions

- 这个文件在 Agent Runtime 里更像 Controller、Executor、Router、State Machine，还是 Utility？
- 它最核心的输入是什么？输出是什么？
- 它依赖哪些模块？哪些模块依赖它？
- 它是否修改状态？修改的是局部状态、会话状态、全局状态，还是外部环境？
- 如果这里出错，用户会看到什么症状？
- 这里有没有隐式假设？例如文件存在、命令存在、模型输出格式正确。
- 这个模块如何测试？单测还是集成测试？
- 如果要加 Trace，应该记录哪些事件？

## Architecture Questions

- 当前项目最接近 Claude Code-like Runtime 的哪一层？
- 哪些缺口是教学简化，哪些是真实架构缺口？
- 如果只有 7 天，只能改一个模块，你选哪个？为什么？
- 哪个模块最能体现 Agent Harness 能力？
- 哪个模块最容易过度设计？
- 这个项目现在离“能跑真实 Coding Task”还差什么？
- 这个项目和 OpenHands / Aider / SWE-agent 的最大差异是什么？

## Design Review Questions

- 你为什么认为当前实现需要重构？请给具体失败场景。
- 新模块负责什么？不负责什么？
- 如果只做 MVP，哪些功能必须砍掉？
- 这个设计会让 Evaluation 更容易，还是只是代码更复杂？
- 错误归谁处理？调用方、被调用方，还是 Runtime？
- Trace 是给谁看的：开发者、用户、评测系统，还是回放系统？
- 如果设计失败，最可能失败在哪里？
- 你怎么证明这不是过度设计？

## Bad Case Questions

- 这次失败的第一个不可恢复错误在哪一步？
- 失败是 Planning、Context、Tool、Edit、Test、Permission、Recovery 哪一层的问题？
- Agent 有没有足够上下文做正确决策？
- Tool 返回的信息 Agent 是否读懂了？
- 如果没有 Trace，你会误判成什么？
- 如果只能改 Prompt / Tool Runtime / Context Manager 其中一个，你改哪个？
- 这个 Bad Case 能否转成 Evaluation Task？

## Roadmap Questions

- 这轮项目改造第一目标是什么：理解、简历、面试、开源、评测？最多选两个。
- 你愿意牺牲什么？速度、深度、完整性、还是美观？
- 本周结束时必须留下什么证据？代码、Trace、测试、文档，还是评测数据？
- 哪个阶段最容易拖延？为什么？
- 这个路线如何变成简历上的一句强描述？

## Memory Questions

Use when the goal is retention.

- 你能不能不用术语，用自己的话复述这个模块的职责？
- 如果明天忘了，你希望笔记里保留哪张图或哪张表？
- 这个知识点和你之前读过的哪个模块有关？
- 它能不能形成一个面试回答模板？
