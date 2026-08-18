---
name: annotate-readable-cn
description: 为源码文件添加「视觉化阅读增益型」中文注释（文件头阅读地图 + ASCII 架构/流程图 + 函数契约 docstring + 分节步骤注释 + 字段表格 + 跨文件关系标注）。目标是帮助用户阅读开源源码时快速理解代码是什么、为什么存在、数据如何流动、与其他文件如何关联。Use when the user asks to 「加注释」「增强可读性」「帮我读源码」「annotate」「add comments for readability」, especially for open-source source reading.
---

# Annotate Readable CN

Add Chinese source annotations that help the user read open-source code faster. The goal is not “more comments”; the goal is a visual reading system that exposes architecture position, data flow, contracts, invariants, design reasons, and cross-file relationships.

Visual structure is part of the skill. File headers, ASCII diagrams, section comments, and field tables are useful because visual scanning is often the fastest way to understand unfamiliar code. But every visual block must carry real reading value.

## When To Use

Use when the user asks to:

- 给源码加中文注释、增强可读性、帮我读源码
- annotate source code for readability
- prepare an open-source file for guided reading
- make source code easier to understand by adding comments directly into the code

Do not use for generic API docs, TODO generation, line-by-line identifier translation, or teaching text detached from source code.

## Core Rule

Before adding any comment, ask: **Will this reduce the reader's future search, confusion, or wrong assumption?**

Useful annotations answer at least one of:

- Where this file/function sits in the system
- Why this unit exists
- What data enters, changes, and leaves
- What contract, invariant, or return shape must be preserved
- Which upstream/downstream code depends on this
- Why a branch, fallback, retry, cache, validation, or abstraction exists
- What is easy to misunderstand or break

Avoid comments that merely translate syntax, such as `count += 1  # 计数器加一`.

## Required Workflow

### 1. Read Before Annotating

Inspect the target file and, when needed, nearby imports/callers/consumers. Build a short reading model:

- Layer: entry / state / tool / node / orchestration / schema / adapter / UI / test
- Public surfaces: classes, exported functions, route handlers, CLI commands, framework hooks
- Inputs and outputs: args, state fields, return shape, mutations, I/O
- Upstream and downstream: who calls this, what this calls, what consumes its result
- Hidden contracts: magic strings, sentinel values, status fields, schema shapes
- Likely reader confusion: what first-time readers will misread

Do not annotate cross-file relationships unless you have verified them.

### 2. Build A Symbol/Object Inventory

Before deciding where to comment, enumerate the file's objects:

- Module-level constants, exported variables, configuration objects, schema objects
- Classes and their role in the system
- Class attributes, instance attributes, properties, and important internal fields
- Public methods and private/helper methods that carry non-obvious behavior
- Top-level functions, callbacks, handlers, decorators, and factory functions
- Important nested objects such as dict payloads, state blocks, dataclasses, TypedDicts, Pydantic models, React components, hooks, or command specs

The annotation must cover every public or reader-critical object at least once, either in a file-level object table, the object's docstring, an inline field comment, or a nearby contract note. Do not leave a class with unexplained attributes or a file with several functions but no function-level reading map.

For templates, read [annotation-patterns.md](references/annotation-patterns.md) §Object Inventory and Class Attribute Table.

### 3. Choose Annotation Intensity

Match density to file complexity:

| File type | Annotation focus |
| --- | --- |
| Simple utility | short file note + targeted “why” comments |
| Data model / schema / config | field table, invariants, downstream usage |
| Long function / orchestration | reading map, flow diagram, phase comments |
| Framework hook / graph node | lifecycle diagram, input/output contract, router behavior |
| Algorithm / parser / state machine | state diagram, invariants, edge cases |
| API route / CLI command | boundary contract, validation, error behavior, consumers |

### 4. Use The Six Annotation Layers Selectively

| Layer | Purpose |
| --- | --- |
| File header reading map | layer, upstream, downstream, core contract, reading order |
| Object/symbol inventory | file-level map of constants, classes, functions, attributes, schemas, handlers |
| Class/function contract docstring | role, reads/writes, calls, returns, invariants |
| ASCII diagram/table | flow, state, field contract, cross-file relationship |
| Section comments | semantic phases in long functions |
| Inline/nearby comments | hidden meanings, sentinel values, side effects, design reasons |

Use visual structures when they improve scanability. Do not force all six layers into every file.

For templates and examples, read [annotation-patterns.md](references/annotation-patterns.md).

### 5. Preserve Code Behavior

Only add or improve comments/docstrings. Do not rename symbols, reorder unrelated code, change logic, or reformat entire files. Preserve useful original comments and upgrade them instead of replacing them blindly.

### 6. Verify Reading Gain

Before finishing, check:

- Public or reader-critical objects are covered: constants, classes, attributes, functions, handlers, schemas, components, hooks, callbacks
- Class-level annotations explain important attributes/properties and what owns or mutates them
- The file header explains layer, upstream, downstream, and key contract when applicable
- Diagrams/tables reduce understanding cost rather than decorate
- Core functions explain reads, writes, calls, returns, and invariants
- Long functions are divided into meaningful phases
- Field comments explain downstream usage or hidden semantics
- Cross-file claims came from code you inspected
- Code behavior is unchanged

For detailed anti-patterns and the full checklist, read [anti-patterns-and-checklist.md](references/anti-patterns-and-checklist.md).

## Output Expectations

When modifying a file, final summary should briefly state:

1. What reading problems the annotations now solve.
2. Which relationships, contracts, or invariants were made explicit.
3. Whether code behavior was unchanged.

Value comes from faster understanding and fewer wrong assumptions, not from comment volume.
