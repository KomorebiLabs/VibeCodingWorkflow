# Annotation Patterns

Use these patterns when applying `annotate-readable-cn`. They are examples, not mandatory blocks. Choose the smallest visual structure that clarifies the source.

## Object Inventory

Use this when a file defines several functions/classes/objects. The goal is to prevent “flow-only” annotation that ignores the actual symbols the reader must understand.

```python
"""
【对象清单】
┌────────────────────────────┬────────────────────┬────────────────────────────┐
│ 对象                       │ 性质               │ 阅读重点                   │
├────────────────────────────┼────────────────────┼────────────────────────────┤
│ DEFAULT_TIMEOUT            │ 模块级常量         │ 控制外部 tool 的超时边界   │
│ AgentRunner                │ 核心运行时类       │ 拥有 loop state 与 executor │
│ AgentRunner.run_step       │ public 方法        │ 单步 planner/tool/reducer   │
│ normalize_tool_result      │ helper 函数        │ 统一下游 router 的输入形状 │
│ ToolResultSchema           │ schema 对象        │ frontend/error handler 依赖 │
└────────────────────────────┴────────────────────┴────────────────────────────┘
"""
```

Include public symbols and private helpers only when they carry non-obvious behavior. Do not list every tiny local helper just to fill the table.

## Class Attribute Table

Use this for classes with important instance attributes, properties, caches, registries, clients, or lifecycle state.

```python
class AgentRunner:
    """
    AgentRunner - 持有单个 Agent 会话的运行时状态与工具执行边界。

    【属性契约】
    ┌────────────────────┬────────────────────────────┬────────────────────────────┐
    │ 属性               │ 谁写入/更新                 │ 为什么读者要关心           │
    ├────────────────────┼────────────────────────────┼────────────────────────────┤
    │ self.state         │ reducer.apply()             │ durable state 的唯一来源   │
    │ self.executor      │ __init__                    │ 所有外部 side effect 边界  │
    │ self.trace         │ run_step()                  │ debug UI 与失败复盘依赖    │
    │ self.max_steps     │ config                      │ 死循环保护，不是性能参数   │
    └────────────────────┴────────────────────────────┴────────────────────────────┘
    """
```

For Python, cover `self.*` attributes that define object behavior. For TypeScript/JavaScript, cover class fields, constructor-injected services, React state/hooks, exported objects, and important module-level registries.

## File Header Reading Map

```python
"""
================================================================================
{relative/path.py} - {一句话职责}
================================================================================

【阅读地图】
    层级：{入口 / 状态 / 工具 / 节点 / 编排 / schema / adapter}
    上游：{谁调用、谁构造、哪个框架生命周期触发}
    下游：{它调用谁、返回给谁、写入什么状态或文件}
    核心契约：{读者必须记住的不变量 / return shape / side effect}

【模块职责】
    {2-4 句话说明这个文件为什么存在。重点写系统角色，不写逐行实现。}

【关键数据流】
    {input/state/config} → {本文件的核心处理} → {output/downstream/side effect}

【阅读提示】
    • 先看 {核心 class/function}
    • 再看 {关键字段/分支}
    • 最后看 {下游关系/错误处理}

================================================================================
"""
```

## ASCII System Position Diagram

```python
"""
【系统位置】

    user request
        │
        ▼
    route_handler
        │  validates input
        ▼
    current_file.current_function   ← 当前文件
        │  normalizes result shape
        ▼
    downstream_consumer
"""
```

Only draw what matters. A diagram should show flow, routing, state transition, or ownership. Do not draw a diagram for trivial linear code.

## Function Contract Docstring

```python
def run_step(state: AgentState) -> AgentState:
    """
    执行 Agent loop 中的一步：planner → tool → reducer。

    【读写契约】
        Reads:
            • state.messages        → 作为 planner 的上下文
            • state.pending_action  → 上一步产生的待执行动作
        Writes:
            • state.trace           → 调试与回放使用
            • state.last_result     → 下一轮 planner 读取
            • state.status          → graph router 的路由信号

    【调用关系】
        planner.decide() → tool_executor.run() → reducer.apply()

    【关键不变量】
        reducer 是唯一允许写 durable state 的位置；tool executor 只能返回结果，不能直接改 state。
    """
```

## Function Flow Diagram

```python
"""
【工作流】

    state
      │
      ▼
    render_context() ──► planner.decide()
      │                        │
      │                        ▼
      │                  tool_executor.run()
      │                        │
      ▼                        ▼
    reducer.apply() ◄──── tool result
      │
      ▼
    updated state
"""
```

Do not copy every line into the diagram. Show major phases and direction.

## Field Contract Table

```python
"""
【状态字段契约】
┌──────────────────────┬────────────────────────────┬────────────────────────────┐
│ 字段                 │ 含义                       │ 下游使用者                 │
├──────────────────────┼────────────────────────────┼────────────────────────────┤
│ messages             │ 下一轮 LLM 的上下文         │ planner.decide()           │
│ trace                │ 可回放的执行轨迹            │ debug UI / evaluator       │
│ status               │ 路由信号                    │ route_after_tool()         │
│ latest_speaker       │ 辩论终止/继续的隐式信号      │ debate_router()            │
└──────────────────────┴────────────────────────────┴────────────────────────────┘
"""
```

Prioritize fields that are cross-file contracts, status signals, enum strings, payload keys, defaults with semantic meaning, and error shapes.

## Section Comments

```python
# ─────────────────────────────────────────────────────────────────────────────
# Phase 2：把外部 tool 输出规范化成 graph router 需要的状态契约
# ─────────────────────────────────────────────────────────────────────────────
# 下游 route_after_tool() 假设 `status` 一定存在，所以失败路径也必须填。
```

Phase titles should describe intent, not syntax. Prefer “构造下游 payload” over “创建字典”.

## Inline And Nearby Comments

```python
return {
    "messages": messages,          # 下一轮 planner 的 LLM 上下文
    "trace_id": trace_id,          # UI 回放和日志检索都用这个稳定 ID
    "status": "needs_review",     # graph router 看到该状态后停止自动执行
}
```

Use nearby comments for hidden contracts:

```python
# `Judge` 不是展示文本，而是 debate_router() 用来判断辩论结束的哨兵值。
investment_debate_state["latest_speaker"] = "Judge"
```

## Cross-File Relationship Comments

```python
# 返回 shape 必须和 frontend 的 ErrorPanel 对齐；它只读取 error.message。
return {"ok": False, "error": {"message": str(exc)}}

# 这个字段由 `route_after_analysis()` 消费，用于决定进入 trader 还是 risk_manager。
state["analysis_complete"] = True
```

Search before making cross-file claims.

## Design Reason Comments

```python
# 不重试 ValidationError：请求结构已经错了，重复调用外部 API 不会修复。
if isinstance(exc, ValidationError):
    raise
```

Prioritize design-reason comments around fallback, retry, timeout, cache invalidation, permission checks, sandbox boundaries, schema validation, error wrapping, state mutation, concurrency ordering, framework-required return shapes, and magic strings.
