---
title: Vibe Coding Workflow — 中文完整控制图
date: 2026-08-10
status: active
version: 5.0-cn
aliases:
  - Komorebi Workflow 中文总图
owner: YangYiTao
type: skill-note
tags:
  - agent-harness
  - vibe-coding
  - komorebi-workflow
  - mermaid
---

# Vibe Coding Workflow v5 — 中文完整控制图

> [!important] 中文阶段口诀
> **捕捉火花 → 搭建舞台 → 风暴构思 → 铸造规格 → 拆分计划 → 点燃编码 → 守住闸门 → 搜索内心 → 撰写报告 → 收束里程碑**

本文件是 [[flowchart]] 的中文对照版本。它与英文图保持相同的阶段语义、Checkpoint、Skill 映射、Worktree 并发、Heart-searching 和 Harness 验收逻辑。

## 1. 总图——从原始想法到已验收里程碑

```mermaid
flowchart TB
    TITLE["KOMOREBI WORKFLOW<br/>从原始想法到已验收里程碑"]
    MANTRA["捕捉火花 → 搭建舞台 → 风暴构思 → 铸造规格<br/>拆分计划 → 点燃编码 → 守住闸门 → 搜索内心<br/>撰写报告 → 收束里程碑"]
    RAW(["原始 Idea<br/>产品灵感 · 项目背景 · 现实问题"])

    TITLE --> MANTRA --> RAW

    subgraph S00["00 · 捕捉火花 · spark-catching"]
        direction LR
        SP0["Harness-Agent 从第一句话开始工作<br/>问题 · 用户 · 为什么现在 · 约束"]
        SP1["idea-refine<br/>把原始想法形成调研框架"]
        SP2["个人 grilling Skill<br/>持续反问前提与是否真的需要开发"]
        SP3["github-research Skill<br/>比较开源产品和基础方案"]
        SP4["粗粒度 Idea 简报<br/>复用 · Fork · 集成 · 自研<br/>架构 · 技术 · MVP · 顺序"]
        SP0 --> SP1 --> SP2 --> SP3 --> SP4
    end

    RAW --> SP0
    SP4 --> G0{"调研 Checkpoint<br/>用户确认开源版图与方向"}
    G0 -- "修改想法或重新调研" --> SP1
    G0 -- "确认" --> R0["heart-searching<br/>记录第一条有效修正"]

    subgraph S01["01 · 搭建舞台 · set-building"]
        direction LR
        BS0["context-engineering<br/>组装最小上下文包"]
        BS1["CLAUDE.md + AGENTS.md<br/>宪法 · 跨平台入口 · Harness 索引"]
        BS2["rules/<br/>workflow · testing · context · docs<br/>worktrees · reflection"]
        BS3["docs/ + 任务提示词目录<br/>活动项目文档骨架"]
        BS4["舞台建立完成<br/>Harness-Agent 已经存在，不在此阶段创建"]
        BS0 --> BS1 --> BS2 --> BS3 --> BS4
    end

    R0 --> BS0
    BS4 --> R1["heart-searching<br/>检查工作区规则是否足够"]

    subgraph S02["02 · 风暴构思 · storm-typing"]
        direction LR
        ST0["interview-me<br/>每轮提出 3–5 个紧密相关问题"]
        ST1["idea-refine<br/>目标 · 用户 · 价值 · 范围 · 非目标"]
        ST2["doubt-driven-development<br/>CLAIM → EXTRACT → DOUBT → RECONCILE"]
        ST3["共识数据包<br/>目标 · 边界 · 成功标准 · 已接受假设"]
        ST0 --> ST1 --> ST2 --> ST3
    end

    R1 --> ST0
    ST3 --> G1{"产品 Checkpoint<br/>用户确认目标 · 范围 · 非目标 · 成功标准"}
    G1 -- "未达成共识" --> ST0
    G1 -- "确认" --> R2["heart-searching<br/>记录讨论中改变的内容"]

    subgraph S03["03 · 铸造规格 · spec-forging"]
        direction LR
        SF0["spec-driven-development<br/>把共识转化为总体方向"]
        SF1["按需设计 Skill<br/>API · UI · 安全 · 性能 · Source"]
        SF2["方向计划<br/>优先级 · MVP/延期范围 · 架构<br/>里程碑 · 指标 · 风险 · 假设"]
        SF3["docs/specs/<br/>Markdown 源文件 + 可选 HTML"]
        SF0 --> SF1 --> SF2 --> SF3
    end

    R2 --> SF0
    SF3 --> G2{"方向计划 Checkpoint<br/>用户确认量化的大方向计划<br/>作为 Harness-Agent 的可演进标准"}
    G2 -- "修改方向" --> SF0
    G2 -- "确认" --> R3["heart-searching<br/>记录计划假设与未解决风险"]

    subgraph S04["04 · 拆分计划 · plan-splitting"]
        direction LR
        PL0["planning-and-task-breakdown<br/>选择下一个连贯的垂直切片"]
        PL1["依赖与所有权地图<br/>文件 · 模块 · 稳定接口 · 风险"]
        PL2["验证边界<br/>A 自动化 · B 手动 · C 检查"]
        PL3["合格的 plan 文件<br/>范围 · 标准 · 风险 · Skill · 交接"]
        PL4["指定任务提示词目录<br/>coding-agent.md + review-agent.md<br/>项目专属开篇提示词"]
        PL0 --> PL1 --> PL2 --> PL3 --> PL4
    end

    R3 --> PL0
    PL4 --> G3{"任务包 Checkpoint<br/>plan 与项目专属 Agent 提示词已确认?"}
    G3 -- "否" --> PL0
    G3 -- "是" --> R4["heart-searching<br/>记录进入实现前的计划缺口"]
    R4 --> MODE{"并发准入判断<br/>任务独立且 /parallel-build 已批准?"}

    subgraph S05A["05A · 点燃编码 · fire-coding · 串行"]
        direction TB
        FS0["一个 Coding-Agent<br/>一个当前文件系统工作区"]
        FS1["可选 incremental-implementation<br/>仅在切片能降低风险或提高恢复性时使用"]
        FS2["只加载任务相关 Skill<br/>TDD · API · UI · 浏览器 · 调试 · 简化"]
        FS3["执行计划中的验证<br/>只执行 A · B 或 C"]
        FS4["项目专属交接<br/>成果 · 文件 · 证据 · 风险 · 下一步"]
        FS0 --> FS1 --> FS2 --> FS3 --> FS4
    end

    subgraph S05B["05B · 点燃编码 · parallel-build · 隔离 Worktree"]
        direction TB
        PW0["一个干净的基线提交<br/>设置与基线验证"]
        PW1["独立性准入<br/>无依赖边 · 所有权互斥<br/>接口稳定 · 无共享迁移/锁文件/生成产物"]
        subgraph WT["任务 Worktree · 默认最多 3 个"]
            direction LR
            WA["任务 A<br/>分支 + Worktree<br/>一个 Coding-Agent"]
            WB["任务 B<br/>分支 + Worktree<br/>一个 Coding-Agent"]
            WC["任务 C<br/>分支 + Worktree<br/>一个 Coding-Agent"]
        end
        PW2["任务本地验证与交接<br/>每个 Worktree 保留"]
        PW3["每个任务独立 Review-Agent<br/>每个任务保留三轮修复上限"]
        PW4["Integration-Agent<br/>独立集成 Worktree<br/>按顺序串行应用已通过分支"]
        PW5["跨任务集成验证<br/>只处理机械冲突<br/>语义冲突返回计划阶段"]
        PW0 --> PW1 --> WA & WB & WC
        WA & WB & WC --> PW2 --> PW3 --> PW4 --> PW5
    end

    MODE -- "否或不确定" --> S05A
    MODE -- "是" --> S05B
    FS4 --> R5["heart-searching<br/>记录实现错误与可复用修正"]
    PW5 --> R5

    subgraph S06["06 · 守住闸门 · gate-reviewing"]
        direction TB
        RV0["全新的 Review-Agent<br/>规格 · 计划 · 改动 · 证据 · 交接"]
        RV1["code-review-and-quality<br/>正确性 · 简洁性 · 架构 · 安全 · 性能"]
        RV2["按需专项视角<br/>security-auditor · test-engineer · web-performance-auditor"]
        RV3["审查报告<br/>严重度 · 路径行号 · 失败场景 · 修改方向"]
        RV0 --> RV1 --> RV2 --> RV3
    end

    R5 --> RV0
    RV3 --> G4{"Gate Checkpoint<br/>pass · needs-fix · escalate"}
    G4 -- "needs-fix · 修复少于 3 轮" --> MODE
    G4 -- "升级或第三轮仍失败" --> HR0
    G4 -- "pass" --> R6["heart-searching<br/>记录审查缺口与已接受权衡"]

    subgraph S07["07 · 搜索内心 · heart-searching"]
        direction LR
        HT0["检查实际阶段产物<br/>交接 · 审查 · 文件 · 证据"]
        HT1["观察与原因证据<br/>哪里错了、漏了或浪费了"]
        HT2["修正目标<br/>未来 Agent 行为如何改变"]
        HT3["只提升可复用记忆<br/>CLAUDE.md 或 rules/<topic>.md 或 rules/learnings/"]
        HT4["反思退出契约<br/>下一阶段影响"]
        HT0 --> HT1 --> HT2 --> HT3 --> HT4
    end

    R6 --> HT0
    HT4 --> S08

    subgraph S08["08 · 撰写报告 · report-writing"]
        direction LR
        RP0["docs/reports/<task>-report.md<br/>权威事实来源"]
        RP1["成果 · 影响范围 · 验证<br/>困难 · 解决方案"]
        RP2["审查决策 · 风险<br/>反思 · 下一步建议"]
        RP3["可选 HTML 视图<br/>仅用于呈现"]
        RP0 --> RP1 --> RP2 --> RP3
    end

    S08 --> R7["heart-searching<br/>记录报告和沟通方面的经验"]

    subgraph S09["09 · 收束里程碑 · milestone-closing"]
        direction LR
        MC0["Harness-Agent 验收<br/>方向计划 · 报告 · 证据 · 风险 · 仓库实际状态"]
        MC1{"里程碑 Checkpoint<br/>用户和 Harness-Agent 都接受?"}
        MC2["还有已批准任务<br/>返回 plan-splitting"]
        MC3["里程碑已验收<br/>呈现证据和剩余风险"]
        MC0 --> MC1
        MC1 -- "否" --> MC2
        MC1 -- "是且还有任务" --> MC2
        MC1 -- "是且没有任务" --> MC3
    end

    R7 --> MC0
    MC2 --> R8["heart-searching<br/>记录验收缺口后再进入下一任务"]
    R8 --> PL0
    MC3 --> DONE(["当前里程碑结束<br/>等待新想法或明确的发布流程"])

    subgraph RECOVERY["恢复路径 · harness-rebooting"]
        direction LR
        HR0["停止盲目修复<br/>建立新的精简上下文包"]
        HR1{"分类根因"}
        HR2["意图或成功标准<br/>返回 storm-typing"]
        HR3["方向计划或契约<br/>返回 spec-forging"]
        HR4["任务大小 · 所有权 · 验证<br/>返回 plan-splitting"]
        HR5["工具或环境故障<br/>debugging-and-error-recovery"]
        HR0 --> HR1
        HR1 -- "意图" --> HR2
        HR1 -- "方向" --> HR3
        HR1 -- "计划" --> HR4
        HR1 -- "工具" --> HR5
        HR5 --> HR4
    end

    HR2 & HR3 & HR4 --> HR_REFLECT["heart-searching<br/>先记录重启教训再重新进入流程"]
    HR_REFLECT -.-> HR2
    HR_REFLECT -.-> HR3
    HR_REFLECT -.-> HR4

    classDef title fill:#14213d,color:#ffffff,stroke:#14213d,stroke-width:3px;
    classDef stage fill:#e7f1ff,stroke:#3867a8,stroke-width:2px;
    classDef skill fill:#eee5ff,stroke:#7048a8,stroke-width:2px;
    classDef gate fill:#ffe4e1,stroke:#c44536,stroke-width:3px;
    classDef worktree fill:#e4f7e8,stroke:#3c8c4a,stroke-width:2px;
    classDef output fill:#dff6fa,stroke:#16879b,stroke-width:2px;
    classDef reflection fill:#f3d9fa,stroke:#862e9c,stroke-width:2px;
    classDef recovery fill:#fff0d2,stroke:#c27b16,stroke-width:2px;
    classDef finish fill:#dff2df,stroke:#2e7d32,stroke-width:3px;
    class TITLE,MANTRA title;
    class SP0,SP1,SP2,SP3,BS0,BS1,BS2,BS3,ST0,ST1,ST2,SF0,SF1,PL0,PL1,PL2,FS0,FS1,FS2,RV0,RV1,RV2,MC0 stage;
    class SP4,BS4,ST3,SF2,SF3,PL3,PL4,FS3,FS4,RV3,RP0,RP1,RP2,RP3,PW2,PW3,PW5 output;
    class SP1,SP2,SP3,ST0,ST1,ST2,SF0,SF1,PL0,FS1,FS2,RV1,RV2 skill;
    class G0,G1,G2,G3,G4,MODE,MC1,HR1 gate;
    class WA,WB,WC,PW0,PW1,PW4 worktree;
    class R0,R1,R2,R3,R4,R5,R6,R7,R8,HT0,HT1,HT2,HT3,HT4,HR_REFLECT reflection;
    class HR0,HR2,HR3,HR4,HR5 recovery;
    class RAW,DONE,MC3 finish;
    style S00 fill:#edf5ff,stroke:#3867a8,stroke-width:2px;
    style S01 fill:#edf5ff,stroke:#3867a8,stroke-width:2px;
    style S02 fill:#f2ebff,stroke:#7048a8,stroke-width:2px;
    style S03 fill:#f2ebff,stroke:#7048a8,stroke-width:2px;
    style S04 fill:#fff0d2,stroke:#c27b16,stroke-width:2px;
    style S05A fill:#e7f1ff,stroke:#3867a8,stroke-width:2px;
    style S05B fill:#e4f7e8,stroke:#3c8c4a,stroke-width:3px;
    style S06 fill:#fff0d2,stroke:#c27b16,stroke-width:2px;
    style S07 fill:#f3d9fa,stroke:#862e9c,stroke-width:2px;
    style S08 fill:#dff6fa,stroke:#16879b,stroke-width:2px;
    style S09 fill:#dff2df,stroke:#2e7d32,stroke-width:2px;
    style RECOVERY fill:#fff0d2,stroke:#c27b16,stroke-width:2px;
    style WT fill:#e4f7e8,stroke:#3c8c4a,stroke-width:2px;
```

### 中文总图阅读重点

- Harness-Agent 从第一句话开始工作，`set-building` 只负责建立工作区，不负责创建 Harness-Agent。
- `source-driven-development` 不参与灵感阶段；它留给后续 API、SDK、框架和库的权威文档核验。
- `github-research` 是 `skills/github-research/SKILL.md`，不是 Prompt 文件。
- `grilling` 是个人 Skill 插槽，不是 Komorebi 仓库依赖。
- 每个完成的阶段都必须进入 `heart-searching`；`harness-rebooting` 之后也必须进入。
- `spec-forging` 有独立的方向计划 Checkpoint；`plan-splitting` 有独立的任务包 Checkpoint。
- `incremental-implementation` 是可选 Skill，不是 `fire-coding` 的强制默认项。
- `milestone-closing` 必须同时通过用户验收和 Harness-Agent 验收。

## 2. 恢复路径——`harness-rebooting`

```mermaid
flowchart LR
    FAIL["第三次修复失败 · 上下文陈旧<br/>方向矛盾 · 工具持续失败"]
    REBOOT["harness-rebooting<br/>新的精简上下文"]
    ROOT{"根因"}
    INTENT["意图或成功标准<br/>storm-typing"]
    DIRECTION["方向计划或契约<br/>spec-forging"]
    TASK["任务大小 · 所有权 · 验证<br/>plan-splitting"]
    TOOL["工具或环境<br/>debugging-and-error-recovery"]
    REFLECT["heart-searching<br/>记录重启教训"]

    FAIL --> REBOOT --> ROOT
    ROOT -- "意图" --> INTENT --> REFLECT
    ROOT -- "方向" --> DIRECTION --> REFLECT
    ROOT -- "计划" --> TASK --> REFLECT
    ROOT -- "工具" --> TOOL --> REFLECT
    REFLECT -.-> INTENT
    REFLECT -.-> DIRECTION
    REFLECT -.-> TASK
```

## 3. 阶段—Skill 挂载图

```mermaid
flowchart TB
    H["Harness-Agent<br/>从 spark-catching 开始持续存在"]
    C["Coding-Agent<br/>每个工作区一个写入者"]
    R["Review-Agent<br/>全新的审查上下文"]
    I["Integration-Agent<br/>批次串行集成"]

    H --> A["spark-catching<br/>idea-refine + 个人 grilling + github-research"]
    H --> B["set-building<br/>context-engineering"]
    H --> D["storm-typing<br/>interview-me + idea-refine + doubt-driven-development"]
    H --> E["spec-forging<br/>spec-driven-development + 按需设计 Skill"]
    H --> F["plan-splitting<br/>planning-and-task-breakdown"]
    H --> G["heart-searching<br/>每个阶段后的反思契约"]
    H --> M["milestone-closing<br/>Harness 验收"]
    C --> J["fire-coding<br/>可选 incremental-implementation + 任务 Skill"]
    R --> K["gate-reviewing<br/>code-review-and-quality + 按需视角"]
    I --> L["parallel integration<br/>已通过分支 + 跨任务验证"]

    classDef harness fill:#eaf2ff,stroke:#5a78a5;
    classDef coding fill:#e8f5e9,stroke:#4f8a58;
    classDef review fill:#fff4d6,stroke:#af842d;
    classDef reflect fill:#f3d9fa,stroke:#862e9c;
    class H,A,B,D,E,F,M harness;
    class C,J,I,L coding;
    class R,K review;
    class G reflect;
```

## 4. 活动项目文档结构

```mermaid
flowchart TB
    ROOT["项目根目录"]
    ROOT --> CLAUDE["CLAUDE.md<br/>宪法 + Rule 索引"]
    ROOT --> AGENTS["AGENTS.md<br/>跨平台兼容"]
    ROOT --> RULES["rules/<br/>workflow · testing · context · docs<br/>worktrees · heart-searching"]
    ROOT --> SKILLS["skills/<br/>github-research + 其他 runtime Skill"]
    ROOT --> PROMPTS["prompts/<br/>共享模板"]
    ROOT --> DOCS["docs/"]

    RULES --> LEARN["rules/learnings/<br/>可复用修正"]
    PROMPTS --> SHARED["coding-agent · review-agent<br/>handoff · integration 模板"]
    DOCS --> SPEC["specs/<br/>方向规格 + 量化方向计划"]
    DOCS --> PLANS["plans/<phase>/<task>/<br/>plan.md + coding-agent.md<br/>+ review-agent.md"]
    DOCS --> REPORTS["reports/<br/>审查 + 交付 + 反思"]
    DOCS --> ARCHIVE["archive/<br/>非活动文档"]
```

## 5. Worktree 隔离与集成

```mermaid
flowchart LR
    BASE["干净基线提交<br/>设置 + 基线验证"]
    ADMIT{"独立且已批准?"}
    SERIAL["串行 fire-coding"]
    subgraph BATCH["隔离批次 · 默认最多 3 个"]
        A["任务 A Worktree<br/>一个 Coding-Agent"]
        B["任务 B Worktree<br/>一个 Coding-Agent"]
        C["任务 C Worktree<br/>一个 Coding-Agent"]
    end
    LOCAL["任务验证 + Review<br/>每项保留三轮上限"]
    INTEGRATE["集成 Worktree<br/>一个 Integration-Agent<br/>按依赖顺序"]
    CROSS["跨任务验证"]
    DECIDE{"用户合入决策"}
    KEEP["保留 dirty 或未集成 Worktree"]
    CLEAN["只清理已集成、已审查且干净的 Worktree"]

    BASE --> ADMIT
    ADMIT -- "否或不确定" --> SERIAL
    ADMIT -- "是 + /parallel-build" --> A & B & C
    A & B & C --> LOCAL --> INTEGRATE --> CROSS --> DECIDE
    DECIDE -- "尚未批准" --> KEEP
    DECIDE -- "批准" --> CLEAN
```

## 6. 状态与 Checkpoint 图

```mermaid
stateDiagram-v2
    [*] --> Idea
    Idea --> ResearchCheckpoint: spark-catching
    ResearchCheckpoint --> SetBuilding: 用户确认
    SetBuilding --> Storming: heart-searching
    Storming --> ProductCheckpoint: 共识数据包
    ProductCheckpoint --> SpecForging: 用户确认
    SpecForging --> DirectionCheckpoint: 量化方向计划
    DirectionCheckpoint --> Planning: 用户确认
    Planning --> TaskPackageCheckpoint: plan + Agent 提示词
    TaskPackageCheckpoint --> Coding: 用户确认
    Coding --> ReviewGate: 验证 + 交接
    ReviewGate --> Repair: needs-fix 且修复少于 3 轮
    Repair --> Coding: 当前执行模式
    ReviewGate --> Reflection: pass
    ReviewGate --> Reboot: escalate 或第三次修复失败
    Reboot --> Reflection: 记录根因
    Reflection --> Reporting
    Reporting --> MilestoneAcceptance
    MilestoneAcceptance --> Planning: 双方接受且还有任务
    MilestoneAcceptance --> [*]: 双方接受且没有任务
    MilestoneAcceptance --> Reboot: 任一方不接受或状态无效

    note right of DirectionCheckpoint
        量化的大方向计划
        Markdown + 可选 HTML
        Harness 的可演进标准
    end note

    note right of TaskPackageCheckpoint
        合格 plan 文件
        项目专属 Coding 提示词
        项目专属 Review 提示词
    end note
```

完整英文版本见 [[flowchart]]，完整文字规范见 [[workflow-guide]]。
