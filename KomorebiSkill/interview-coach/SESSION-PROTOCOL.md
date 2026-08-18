# Session Protocol — interview-coach v0.4

> **Companion to**: `PROGRESS-FORMAT.md`
> **Skill version**: 0.4

This file defines the **session lifecycle** of an interview-coach session — when it starts, how it pauses, how it resumes, and how it ends. It binds together `SKILL.md`'s hard rules with `PROGRESS-FORMAT.md`'s state schema.

---

## The Three Levels of "Session"

The skill operates at three nested scopes. Conflating them is the #1 source of bugs.

| Level | Trigger | End | State written to |
|-------|---------|-----|-------------------|
| **Round** | User answers a question | Coach emits Step ① + Step ②, then asks next question | Working memory only (NOT progress.md) |
| **Module session** | `/interview-coach start <module>` or `resume` | `default_depth_reached` / `打穿` / `user_pause` / `coverage_complete` | One Session History entry + Module State Map update |
| **Coaching session** | First `/interview-coach` invocation in a project | `/interview-coach end` or workspace close | File header fields + cumulative state across modules |

A coaching session contains N module sessions. A module session contains N rounds.

---

## Coaching Session Start (when `/interview-coach` is first invoked)

Order matters. Do not skip steps.

### Step 1: Verify workspace state

Read in order:

1. `<project>/Information/coach/module-map.yaml` — if missing, run JD onboarding (see §"JD Onboarding" below).
2. `<project>/Information/coach/progress.md` — if missing, create from template (Appendix B).
3. JD file per `jd-loading.md` 4-tier priority.

### Step 2: Check JD checksum

Compute sha256 of the resolved JD file. Compare to `progress.md` header `_JD checksum_`.

- **Match** → continue.
- **Mismatch** → prompt the user: "JD.md has changed since last session. Want to re-anchor baseline scores? (yes/no)". See `PROGRESS-FORMAT.md` §"Failure Modes" for the full protocol.
- **No prior checksum** (progress.md just created) → write the current checksum and continue.

### Step 3: Load module state

Read the Module State Map. Summarize for the user:

> "Welcome back. Here's where you are:
> - ✅ context_engineering (4.0, weak: L6 Production)
> - 🔄 tool_use (in progress, paused mid-session)
> - ⬜ agentic_loop, memory, planner, evaluation
> 
> What do you want to do? Resume tool_use, start a new module, or see the roadmap?"

### Step 4: Wait for user intent

Do NOT auto-start a module. Wait for explicit input.

---

## Module Session Start (`/interview-coach start <module>` or `resume`)

### When `start <module>` is invoked

1. Validate module exists in `module-map.yaml`.
2. Update Module State Map → status `in_progress`.
3. Read the L0 (module positioning) question for this module's root. See `decision-tree.md` §"L0: Module Positioning" (v0.4 — L0 is redefined from v0.3's bare trigger).
4. Ask the L0 question.

### When `resume` is invoked

1. Find the most recent module with status `in_progress` or `paused`.
2. Read its last Session History entry → restore: `current_root`, `current_layer`, `coverage`, `round_count`, `consecutive_含糊_count`.
3. Find the next unanswered question (the layer after the last emitted Step ②).
4. Briefly tell the user where they're resuming: "Resuming tool_use at L3 Engineering, round 3 of 5."
5. Ask the next question.

---

## During Rounds (Step ① → Step ② → next question)

For each round, follow `dialectical-template.md`:

1. User answers.
2. Coach evaluates against 5-tier rubric (decision-tree.md §2).
3. Coach emits **Step ①** (4-section dialectical evaluation).
4. Coach emits **Step ②** (5-section round summary, including v0.4 cross-module hook).
5. Coach asks the next question, OR detects a module-end condition.

**Working memory** during rounds:

- `current_root`, `current_layer`, `coverage`, `round_count`, `consecutive_含糊_count`, `current_question_pool` (randomly selected from `module-map.yaml`'s `question_pool_size` — see decision-tree.md §"Question Pool Rotation").

**Working memory is NOT written to progress.md mid-module** — only at module-end. This avoids creating one Session History entry per round (too noisy).

---

## Module Session End

AI MUST detect one of these end conditions:

| Condition | Trigger | What happens |
|-----------|---------|--------------|
| `default_depth_reached` | `round_count >= module.default_depth` | Proceed to Step ③ (module-end output) |
| `打穿` | `consecutive_含糊_count >= 2` (or after v0.4 auto-hint: still ≤ 含糊 after 1 hint + 1 retry) | Proceed to Step ③ |
| `user_pause` | User invokes `/interview-coach pause` | Save partial state, NO Step ③ output |
| `coverage_complete` | All 6 layers (L1–L6) are covered | Proceed to Step ③ |

When `default_depth_reached` / `打穿` / `coverage_complete`:

1. Coach emits **Step ③** (module-end output from `grading-rubric.md` §4).
2. **MANDATORY** — append a Session History entry to `progress.md`. See `PROGRESS-FORMAT.md` §"When AI Writes".
3. Update Module State Map → status `completed` or `打穿`, fill in `Last Score` and `Weak Dim`.
4. Tell the user the session is complete: "Module session done. Results saved to progress.md. Use `/interview-coach next` to move to the next module, or `/interview-coach end` to finish the coaching session."

When `user_pause`:

1. NO Step ③ output (the session is incomplete).
2. **MANDATORY** — append a Session History entry with `End condition: user_pause`.
3. Update Module State Map → status `paused`.
4. Tell the user: "Paused. Progress saved. Use `/interview-coach resume` to continue."

---

## Coaching Session End (`/interview-coach end` or natural close)

This is a v0.4 NEW hard rule (not in v0.3). When the user is done with the entire coaching session (not just one module), AI MUST:

1. Check the Module State Map for any module with status `in_progress`. If found, mark it `paused`.
2. Update `progress.md` header `_Last updated_` field.
3. Emit a **Session Summary** for the coaching session as a whole:

```md
## Coaching Session Summary — Session NNNN

- **Modules covered this session**: [list with scores]
- **Total rounds this session**: <sum>
- **Modules still in_progress or paused**: [list]
- **Suggested next session focus**: [weak module from `/interview-coach weak` output] 
- **Cross-module patterns observed**: [e.g. "user consistently underweights adversarial robustness across 3 modules"]
```

4. Ask: "Want to end the coaching session, or continue with another module?"

---

## Auto-Write Discipline (v0.4 hard rule)

In v0.3, writing to `progress.md` happened only on `/pause` (which is rare — most users just close the chat). In v0.4, **AI MUST auto-write to progress.md at every module end**, regardless of whether the user explicitly invokes `/pause`.

Failure to auto-write causes:

- Lost work when the user closes the chat
- Impossible resume (no state to load)
- Inaccurate `/interview-coach weak` output

AI MUST treat `progress.md` writes with the same discipline as `learn-agent`'s session summaries — non-negotiable.

---

## JD Onboarding (when no JD file is found)

This is a v0.4 NEW flow (v0.3 had no fallback — Tier 4 just aborts).

When `start <module>` is invoked but no JD file can be located:

1. AI emits the onboarding prompt:

   ```
   [interview-coach] No JD file found. Pick one:
   1. Use the built-in DeepSeek Harness JD (covers Agent Harness research/engineering/product/PM roles — good general-purpose baseline).
   2. Use the built-in Generic Agent Engineer JD (covers most LLM Engineer / Agent Engineer JD bullets from public postings).
   3. I'll paste a path to my own JD.md.
   4. Skip JD anchoring — score without JD baseline (★ 补充项 mechanism still works, but no per-dim anchoring).
   ```

2. Wait for user choice.
3. Resolve the choice:
   - (1) → use `references/templates/deepseek_Harness_JD.md`
   - (2) → use `references/templates/generic_Agent_Engineer_JD.md` (v0.4 NEW — see Appendix C)
   - (3) → user provides path, validate per `jd-loading.md` §3.1
   - (4) → proceed without JD; all scores are advisory only, ★ 补充项 marks everything
4. Persist the choice to `progress.md` header.

---

## Resume Failure Modes

### progress.md exists but the in_progress module's last state is ambiguous

AI defaults to **the highest layer reached** (most recent `Step ②-4`) and re-asks the question for that layer. This is conservative — better to repeat than to skip.

### Multiple modules are `in_progress` (shouldn't happen, but...)

AI picks the most recent one (by `Updated` column) and resumes that one. The others are automatically downgraded to `paused`.

### progress.md has a `completed` module with an empty `Last Score`

Something went wrong. AI asks: "I have a record of completing tool_use but no score. Want me to re-do it, or just clear the record?"

---

## Appendix A: Round Numbering

Round numbers are **per-module-session**, not global. A `Resume` after a pause continues from where round count left off within that module.

Example: User does round 1, 2, pauses. Resumes next day. New round count = 3 (not 1).

---

## Appendix B: progress.md Empty Template

```md
# interview-coach Progress Log

_Project_: <project name>
_JD file_: <TBD — onboarding will set this>
_JD checksum_: <TBD>
_Skill version_: 0.4
_Created_: <today>
_Last updated_: <today>

## Module State Map

| Module | Root | Weight | Status | Last Score | Weak Dim | Updated |
|--------|------|--------|--------|------------|----------|---------|
| <module-1> | <A–F> | <weight> | not_started | — | — | — |
| <module-2> | <A–F> | <weight> | not_started | — | — | — |
| ... | | | | | | |

## Session History

(empty — first session will append the first entry)
```

---

## Appendix C: Generic Agent Engineer JD (placeholder for v0.4)

The full file is `references/templates/generic_Agent_Engineer_JD.md`. It covers the common JD bullets seen in public postings for "LLM Engineer" / "Agent Engineer" / "AI Engineer" roles, without being tied to any specific team (unlike `deepseek_Harness_JD.md`).

If you want to author this file, the suggested sections are:

- 团队: "Generic Agent Engineer JD — public postings synthesis"
- 岗位能力: 8–10 capabilities covering LLM API, Tool Use, Memory, Planner, Context Engineering, Evaluation, Production, Adversarial
- 权重: 3–5 for core capabilities
- 加分项: open-source, papers, deployment experience
- 反模式: "happy path only", "no concurrency", "trust the LLM", etc.
- 补充项 ★: same as deepseek template

This file is v0.4 NEW and is optional — the skill works without it. With it, users without a custom JD get a reasonable baseline.