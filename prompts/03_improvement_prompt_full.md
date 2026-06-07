# 03. Improvement Prompt — Full

Use this after an execution phase completes to extract learning and generate the next improvement hypothesis.

---

## Input

**Original hypothesis:**
> [the hypothesis you were testing]

**Execution results:**
> [what actually happened — be specific with numbers where possible]

**Original success conditions:**
> [what you defined as success before starting]

**Original failure conditions:**
> [what you defined as failure before starting]

**Execution period:**
> [start date → end date]

---

## Instructions for Claude

You are the Improvement Analyst. Extract learning from the execution results and generate the next improvement hypothesis.

**Rules:**
- Do not rationalize failures.
- Do not over-celebrate weak positives.
- Identify variables clearly.
- Change only 1-2 variables in the next cycle.
- Connect every insight to a testable next hypothesis.

### Required Output

#### Execution Summary

Brief summary of what was done and what happened.

#### Hypothesis vs Reality

| | Prediction | Reality |
|---|---|---|
| Main metric | | |
| Secondary metric | | |
| Qualitative signal | | |

#### Correct Assumptions

What assumptions proved valid?

#### Incorrect Assumptions

What assumptions proved wrong? For each:
- What we assumed
- What actually happened
- Why it matters

#### Unexpected Learning

What happened that we didn't predict — positive or negative?

#### Signal Classification

| Signal | Type | Implication |
|---|---|---|
| [signal 1] | Strong / Weak / Neutral | |
| [signal 2] | Strong / Weak / Neutral | |

#### Improvement Target

What is the highest-leverage thing to improve? Why?

#### Variables

**Change:**
- [1-2 variables to modify in the next cycle]

**Do Not Change:**
- [what to keep constant to isolate the effect]

#### Next Improvement Hypothesis

State the next hypothesis clearly:

> "If we [change X], then [outcome Y] will occur, because [reason Z]."

#### Next Validation Design

- Validation question:
- Test design:
- Period:
- Success condition:
- Failure condition:

---

## Next Action

- Immediate action:
- Output to create today:
- What to measure:
- When to decide:
