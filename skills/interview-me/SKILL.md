---
name: interview-me
description: Use when a request is ambiguous about its intended outcome, users, constraints, success criteria, or priorities, or when the user explicitly asks to be interviewed or stress-tested.
---

# Interview Me

Extract the user's actual intent before the request becomes a spec, plan, or implementation. Produce a confirmed statement of intent for downstream skills.

## When to Use

Use when one or more of these is unclear:

- Who benefits and why the work is needed now
- What outcome or success looks like
- Which constraint or trade-off is binding
- What is explicitly out of scope
- Which of several reasonable priorities the user prefers

Do not use for unambiguous small edits, mechanical operations, pure information requests, or when the user explicitly prioritizes speed over clarification.

## Process

### 1. State the current hypothesis

Write one sentence describing your best interpretation and a confidence estimate. If confidence is below 70%, name the missing information.

```text
HYPOTHESIS: <current interpretation>
CONFIDENCE: <0-100>% — <what remains unclear, when below 70%>
```

### 2. Ask a focused batch of questions

Ask **3–5 tightly related questions per round**, not one question at a time. Each question must include a short working guess so the user can correct it quickly.

```text
Q1: <focused question>
GUESS: <current hypothesis>

Q2: <focused question>
GUESS: <current hypothesis>
```

Keep one round focused on the same uncertainty. Do not ask questions whose answers are already established. Use a smaller batch when only one or two uncertainties remain, or when a question depends directly on another answer.

### 3. Separate actual wants from expected answers

Watch for best-practice language without a concrete outcome: “scalable,” “modern,” “clean,” “robust,” or “the standard approach.” Ask what the user would choose if they did not need to justify the decision. Treat “should want” as an assumption to test, not as the requirement.

### 4. Restate the intent

When the model is stable, write a compact restatement using the user's language:

```text
Here is what I now think you want:
- Outcome: <what should exist or change>
- User: <who benefits>
- Why now: <reason or trigger>
- Success: <observable result>
- Constraint: <binding limit or priority>
- Out of scope: <what is explicitly not being built>
```

Ask for an explicit confirmation or correction. Do not treat “whatever you think,” “sounds good,” or silence as confirmation.

### 5. Stop or continue

Stop when the user explicitly confirms the restatement and you can reasonably predict their reaction to the next few relevant questions. If the user corrects it, incorporate the correction and restate again. If several rounds produce no increase in confidence, identify the missing foundational decision instead of continuing indefinitely.

## Output

The deliverable is the confirmed statement of intent with explicit user approval. Do not produce a spec, plan, task list, or code from this skill; hand the confirmed intent to the appropriate downstream skill.

If the user wants the intent preserved across sessions, offer to save it to `docs/intent/<topic>.md`; save only after confirmation.

## Interaction with Other Skills

- **`idea-refine`**: downstream when the confirmed intent needs alternatives, scope shaping, or convergence.
- **`spec-driven-development`**: downstream when the confirmed intent is concrete enough to formalize.
- **`planning-and-task-breakdown`**: follows the spec, not the original ambiguous request.
- **`doubt-driven-development`**: reviews a decision or artifact later; it does not replace intent extraction.
- **`source-driven-development`**: orthogonal; use it when framework or library facts need authoritative verification.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| “The ask is clear enough.” | If the outcome, constraint, or non-goal cannot be stated, an assumption remains. |
| “Whatever you think is best.” | This delegates a decision; offer two concrete trade-offs and ask the user to choose. |
| “I’ll figure it out while building.” | Moving unresolved intent into implementation creates avoidable rework. |
| “Sounds good, let’s start.” | Confirm the concrete restatement; polite agreement is not explicit approval. |

## Red Flags

- Asking more than five questions in one round or asking unrelated questions together
- Asking questions without a working hypothesis
- Starting a spec, plan, or implementation before intent is explicitly confirmed
- Treating a vague delegation as a final product decision
- Repeating rounds without increasing confidence or surfacing a new decision

## Minimum Exit Check

Before handing off, confirm that:

- A hypothesis and confidence estimate were stated
- Questions were grouped into focused batches of no more than five
- The restatement includes Outcome, User, Why now, Success, Constraint, and Out of scope
- The user explicitly confirmed or corrected the restatement
