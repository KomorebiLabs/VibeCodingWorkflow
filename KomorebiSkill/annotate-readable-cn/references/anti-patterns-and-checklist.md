# Anti-Patterns And Checklist

## Anti-Patterns

| Anti-pattern | Why it hurts reading | Replace with |
| --- | --- | --- |
| 巨大文件头但没有上下游 | 好看但不能帮助定位 | 阅读地图：层级 / 上游 / 下游 / 契约 |
| ASCII 图画了线性代码 | 图比代码还难读 | 只画跨阶段、跨文件、状态机、分支流程 |
| 每行都翻译变量名 | 噪音淹没重点 | 只注释隐藏语义和下游用途 |
| 字段表列全局部变量 | 表格失焦 | 只列跨文件字段、状态字段、payload 字段 |
| 注释里发明架构 | 误导读者 | 只写代码能证明的关系 |
| 删除原作者注释 | 丢失项目语境 | 在原注释基础上升级 |
| 分节标题只有“第一步/第二步” | 没有信息 | 标题写阶段目的和下游依赖 |
| 解释基础语法 | 浪费阅读时间 | 假设读者会编程，只解释项目语义 |
| 视觉横线下面没有说明 | 变成装饰噪音 | 横线后补阶段目的/下游依赖，或删除 |
| 注释只讲流程，不覆盖对象 | 读者知道“怎么流”，但不知道每个函数/类/属性是什么 | 先列对象清单，再补类属性表/函数契约 |
| 类 docstring 不解释属性 | 读者仍需逐个搜索 `self.*` | 加属性契约表：属性 / 谁写 / 为什么重要 |
| 只注释 public 函数，忽略关键 helper | helper 承载真实逻辑，阅读断层 | 对 reader-critical helper 加一句角色/调用关系 |
| 工作流图覆盖过多细节 | 难以维护且难读 | 图只表达阶段和方向，细节留给代码 |

## Comments To Avoid

Do not add comments like:

```python
count += 1  # 计数器加一
name = get_name()  # 获取名称
return result  # 返回结果
```

Use comments like:

```python
# `retry_count` 同时是死循环保护；route_after_failure() 超过 3 次会转人工处理。
retry_count += 1
```

## Language Rules

- 默认使用简体中文写注释。
- 保留代码标识符、文件路径、类名、函数名、协议名、框架术语英文原文。
- 第一次出现重要术语时可双语：`情景记忆 (episodic memory)`。
- 使用项目自己的词汇，不强行重命名概念。
- 语气中立、技术化、面向阅读效率。
- 不写玩笑、吐槽、夸奖式注释。

## Editing Boundaries

1. Do not change runtime logic.
2. Do not rename symbols.
3. Do not reformat unrelated code.
4. Do not reorder imports unless the user explicitly asks or the project formatter does it.
5. Preserve useful original comments.
6. If original comments are wrong, stale, or vague, improve them rather than deleting author intent.
7. Cross-file relationships must be confirmed by inspection.

## Verification Checklist

Before finishing, verify:

- [ ] Public or reader-critical objects are covered: constants, classes, attributes, functions, handlers, schemas, components, hooks, callbacks.
- [ ] Each important class explains its role and its key attributes/properties.
- [ ] Important helper functions that carry real behavior are not left anonymous.
- [ ] File header explains layer, upstream, downstream, and key contract when applicable.
- [ ] ASCII diagrams or tables reduce understanding cost rather than decorate.
- [ ] Core functions explain reads, writes, calls, returns, and invariants.
- [ ] Long functions are divided into meaningful phases.
- [ ] Field comments explain downstream usage or hidden semantics.
- [ ] Invariants, sentinel values, magic strings, or routing signals are marked.
- [ ] Obvious line-by-line translation comments were avoided.
- [ ] Code behavior was not changed.
- [ ] Cross-file relationships came from code actually inspected.
- [ ] Annotation density is proportional to complexity.

## Final Summary Template

When reporting completion, mention:

1. What reading problems the annotations now solve.
2. Which relationships, contracts, or invariants were made explicit.
3. Whether code behavior was unchanged.

Do not claim the result is good because it has many comments. The metric is whether future reading is faster and less error-prone.
