# interview-coach

A decision-tree-based Agent Harness interview coach that **interrogates instead of tutors**. Default-no-answer mode, 5-tier response evaluation, 4-dimensional scoring (Design / Runtime / Adversarial / Production), JD-anchored grading with `★ 补充项` traceability.

> **Read [`SKILL.md`](./SKILL.md) first.** This README is the human-facing overview. SKILL.md is the operational entry point and contains the slash command index.

---

## What This Skill Does

- **Asks 6–7 layered questions per project module**, from "what is an agentic loop" (L0) up to "what's the cost / scaling / observability story" (L6).
- **Evaluates every answer against a 5-tier rubric** (`未答 / 含糊 / 合理 / 很强 / 极强`) and branches accordingly (advance / repeat / hint / 打穿).
- **Scores the module on 4 dimensions** — Design / Runtime / Adversarial / Production — using sub-criteria that anchor to your JD.
- **Persists state across sessions** in `Information/coach/progress.md` so you can pause, resume, and run `/interview-coach weak` to see where you're weakest.
- **Detects cross-module patterns** — if you keep saying the same thing in different modules, the coach surfaces it.

The skill is **NOT** a tutorial. It does not teach you Agent engineering. It pushes you to think out loud against a rubric and shows you where your reasoning is shallow.

---

## Who This Is For

- **Agent engineers preparing for a serious interview** (DeepSeek, Anthropic, OpenAI, LangChain, etc.).
- **Engineers who want a stress test** of their Agent design thinking before committing to an architecture.
- **Teams using this as a calibration exercise** to align on "what does a 4/5 answer look like in our org".

Not for: casual chat about Agents, learning Agent basics (use `learn-agent` instead), building an Agent (use `babysit` / `learn-agent`).

---

## How It Works (High-Level)

```
[User starts coaching session]
        ↓
[JD onboarding if no JD.md found]
        ↓
[AI loads module-map.yaml, picks a module]
        ↓
[L0 question: "where does this module sit?"]
        ↓
[L1 → L2 → ... → L6, advancing by tier]
        ↓
[Per round: Step ① evaluation + Step ② round summary]
        ↓
[Module end: 4-dim scores + cross-module hooks + auto-write to progress.md]
        ↓
[User picks: next module / pause / deep-retry / end]
```

Every round follows the dialectical flow (`references/dialectical-template.md`). Every score is JD-anchored (`references/jd-loading.md` §4). Every state change is auto-written to `Information/coach/progress.md`.

---

## Installation

The skill ships in three locations (byte-identical, see "Cross-Platform" in `SKILL.md`):

- Cursor: `~/.cursor/skills/interview-coach/`
- Claude Code: `~/.claude/skills/interview-coach/`
- Codex CLI: `~/.codex/skills/interview-coach/`

If you cloned this repo, ensure all three are populated. To verify, run:

```bash
# in powershell
$dirs = @("$HOME\.claude\skills\interview-coach", "$HOME\.codex\skills\interview-coach", "$HOME\.cursor\skills\interview-coach")
Get-ChildItem $dirs -Recurse -File | Get-FileHash -Algorithm SHA256 | Group-Object Hash | Where-Object Count -eq 3
```

If you see file groups where all 3 hashes match, you're synced. If you see "lone" hashes, those files are out of sync — re-run the sync script in `VERSIONING.md`.

---

## First-Time Setup

### 1. Create the project workspace

```bash
mkdir -p my-project/Information/coach
```

### 2. Copy the module map

```bash
cp <skill-dir>/project-templates/module-map-template.yaml \
   my-project/Information/coach/module-map.yaml
```

Edit `module-map.yaml` to list your project's 6 modules, set each module's `tree_root` (A–F), and define `default_depth` (3–7).

### 3. Set up JD

Either:

- **(a) Use your own JD**: drop `JD.md` anywhere in the project. The skill searches `Information/coach/JD.md`, `Information/deepseek_Harness_JD.md`, `JDs/*.md` first.
- **(b) Use a built-in**: the skill has two built-in templates — `references/templates/deepseek_Harness_JD.md` (specific to Agent Harness teams) and `references/templates/generic_Agent_Engineer_JD.md` (broader, public-posting synthesis). On first run with no JD found, the skill prompts you to pick one.
- **(c) Skip JD anchoring**: scores will all be `★ 补充项` (advisory only).

See `references/jd-loading.md` for full format spec.

### 4. Apply .gitignore recommendations (optional but recommended)

```bash
cat <skill-dir>/project-templates/.gitignore-template >> my-project/.gitignore
```

This gitignores `progress.md` (your private scores) and `Information/coach/state/` (legacy v0.3 location).

---

## Usage

Open your project directory and run the slash command in your Agent host:

| Action | Command |
|--------|---------|
| First-time setup (JD onboarding) | `/interview-coach` |
| Start a specific module | `/interview-coach start <module-name>` |
| Resume last in-progress module | `/interview-coach resume` |
| Pause mid-module (auto-saves) | `/interview-coach pause` |
| Start the next module by weight | `/interview-coach next` |
| End coaching session | `/interview-coach end` |
| See current progress | `/interview-coach progress` |
| See your weakest modules | `/interview-coach weak` |
| Get a roadmap suggestion | `/interview-coach roadmap` |
| Force L4–L6 coverage | `/interview-coach deep` |
| Skip L0 / L4–L6 | `/interview-coach quick` |
| Mid-round hint (1=concept cue, 2=analogy, 3=near-answer) | `/interview-coach hint [N]` |
| Mid-round explanation | `/interview-coach explain` |
| Swap JD mid-project | `/interview-coach jd-swap <path>` |
| Reset all module states | `/interview-coach reset` |
| Show version + changelog | `/interview-coach version` |
| Print this command index | `/interview-coach help` |

**Full reference**: see `SKILL.md` for behavior details per command.

---

## The Decision Tree

The skill has **6 root nodes** (one per Agent engineering competency area) × **7 layers** (L0 module positioning → L6 production reality). See `references/decision-tree.md` for the full tree and per-layer question instances.

### 6 Root Nodes

| Root | Competency area |
|------|-----------------|
| **A** | Agentic Loop & State Machine |
| **B** | Tool Use & External I/O |
| **C** | Memory & Persistence |
| **D** | Planning & Multi-Step Reasoning |
| **E** | Context Engineering |
| **F** | Evaluation, Observability & Ops |

### 7 Layers

| Layer | Title | Primary dim |
|-------|-------|-------------|
| L0 | Module Positioning | (meta) |
| L1 | Concepts | Design |
| L2 | Architecture | Design + Runtime |
| L3 | Engineering | Runtime |
| L4 | Tradeoffs | Design + Runtime |
| L5 | Adversarial | Adversarial |
| L6 | Production | Production |

`/quick` skips L0 and L4–L6. `/deep` forces L4–L6.

---

## The 4-Dimensional Grading

Each module is scored on 4 dimensions, each with N sub-criteria. The dim score = `N - (count of unsatisfied sub-criteria)`.

| Dim | N | Sub-criteria |
|-----|---|--------------|
| Design | 5 | Concept map, State model, Tool boundary, Agent split, Failure modes |
| Runtime | 4 | Concurrency, Ordering, Error propagation, Latency |
| Adversarial | 5 | Prompt injection, Tool abuse, Deadlock, Jailbreak, Cost DoS |
| Production | 5 | Cost, Observability, Scaling, Ops, Reliability |

**Coverage gate**: if a dim is not probed at any layer (e.g. you打穿 before L5), it scores `not_covered`, NOT a default 3. The Module End output flags `深度不足` and recommends `/interview-coach deep`.

Full rubric: `references/grading-rubric.md`.

---

## JD Anchoring & `★ 补充项`

Every score references a specific JD clause. When the user surfaces a criterion not in the JD, it's marked `★ 补充项`. The skill periodically asks "want to add this to JD `## 补充项 ★`?" — keeping the JD living and evolving.

This makes scores:

- **Reproducible** — two coaches running the same JD on the same user get near-identical scores.
- **Auditable** — you can see "this 4 came from JD §1.4, this ★ came from the skill".
- **Adaptive** — when you change JD (job switch), scores can be re-anchored automatically.

Full mechanism: `references/jd-loading.md` §4.

---

## Persistent State (`progress.md`)

State is auto-written to `<project>/Information/coach/progress.md` at every module end. This file is gitignored by default. The schema:

```md
# interview-coach Progress Log

_Project_: <name>
_JD file_: <path>
_JD checksum_: sha256:...
_Skill version_: 0.4
_Created_: YYYY-MM-DD
_Last updated_: YYYY-MM-DD (session NNNN)

## Module State Map
| Module | Root | Weight | Status | Last Score | Weak Dim | Updated |
...

## Session History
### Session NNNN — YYYY-MM-DD HH:MM
- Module, Root, Rounds, Coverage, 4-dim scores, ...
...
```

Full schema: `PROGRESS-FORMAT.md`. Lifecycle: `SESSION-PROTOCOL.md`.

---

## File Map

| File | Purpose |
|------|---------|
| `SKILL.md` | Operational entry point. Hard rules + slash command index. |
| `README.md` | You are here. Human-facing overview. |
| `PROGRESS-FORMAT.md` | Schema for `progress.md`. |
| `SESSION-PROTOCOL.md` | Session lifecycle (start / pause / resume / end). |
| `references/jd-loading.md` | JD lookup priority + ★ 补充项 mechanism. |
| `references/decision-tree.md` | 6 roots × 7 layers + 5-tier branching + question pools. |
| `references/grading-rubric.md` | 4-dim scoring with sub-criteria. |
| `references/dialectical-template.md` | Step ① + Step ② output format. |
| `references/templates/deepseek_Harness_JD.md` | Built-in JD template (Agent Harness focus). |
| `references/templates/generic_Agent_Engineer_JD.md` | Built-in JD template (broad public-posting synthesis). |
| `project-templates/module-map-template.yaml` | Template for `module-map.yaml`. |
| `project-templates/.gitignore-template` | .gitignore rules for progress.md. |

---

## Cross-Platform

The skill is byte-identical across Cursor / Claude Code / Codex CLI. To verify:

```bash
# powershell
$dirs = @("$HOME\.claude\skills\interview-coach", "$HOME\.codex\skills\interview-coach", "$HOME\.cursor\skills\interview-coach")
Get-ChildItem $dirs -Recurse -File | Get-FileHash -Algorithm SHA256 | Group-Object Hash | Where-Object Count -ne 3
```

(Empty output = perfectly synced.)

If hashes diverge, see `VERSIONING.md` for the sync protocol.

---

## Versioning

Current version: **0.4.0**. See `SKILL.md` CHANGELOG section for what changed.

When you change behavior:

1. Bump `version` in `SKILL.md` front-matter.
2. Append to CHANGELOG.
3. Sync to all three host directories and verify hashes match.

---

## Philosophy (in one paragraph)

Interview prep for Agent engineers is dominated by content that teaches you what to say, not how to think. This skill inverts the model: it asks questions you can't easily game, evaluates your answers against a JD-anchored rubric, and writes the result down so you can see your weak spots compounding across modules. The goal is not to pass a specific interview — it's to develop the kind of thinking that survives any interview, by反复 exposing the gaps between what you think you know and what you can actually articulate under interrogation.