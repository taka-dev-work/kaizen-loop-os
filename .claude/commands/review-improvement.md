# Review Improvement

**Source of truth:** `prompts/03_improvement_prompt_full.md`

Use this command after an execution phase to extract learning and generate the next improvement hypothesis.

## When to Use

- User has completed an execution phase and has results
- User needs to compare hypothesis vs reality
- User needs to identify which variables to change in the next cycle
- User needs to generate the next improvement hypothesis and validation design

## Input to Collect

Ask the user for:

1. Original hypothesis (what was being tested)
2. Execution results — with numbers wherever possible
3. Original success conditions (from the validation design)
4. Original failure conditions
5. Execution period (start date → end date)
6. Execution log summary (optional but improves output quality)

## Process

Follow `prompts/03_improvement_prompt_full.md` in full:

1. Organize execution results against success/failure conditions
2. Classify signal strength (strong/weak/neutral positive or negative)
3. Compare hypothesis to reality (table format)
4. Identify correct assumptions
5. Identify incorrect assumptions with root cause hypotheses
6. Identify unexpected learning (positive and negative)
7. Select the improvement target (highest-leverage variable)
8. Define variables to change (maximum 2) and variables to keep constant
9. Generate next improvement hypothesis in the form: "If X, then Y, because Z"
10. Design next validation

## The One-Variable Rule

**Change only 1-2 variables per improvement cycle.**

If you change more than 2 variables and results change, you cannot identify the cause.
This is the most common mistake in improvement loops.

## Signal Classification Reference

| Signal Level | Definition | Action |
|---|---|---|
| Strong positive | Results clearly exceeded success conditions | Continue; prepare to scale |
| Weak positive | Results partially met success conditions | Improve one variable; retest |
| Neutral | Results neither confirm nor deny the hypothesis | Re-design the test |
| Weak negative | Results partially met failure conditions | Pivot one variable |
| Strong negative | Results clearly met failure conditions | Stop or major pivot |

## Output Format

```md
# Improvement Review

## Original Hypothesis

## Execution Period

## Results Summary

## Hypothesis vs Reality
| | Predicted | Actual | Gap |
|---|---|---|---|

## Signal Classification
| Signal | Level | Implication |
|---|---|---|

## Correct Assumptions

## Incorrect Assumptions
| Assumption | What Happened Instead | Root Cause |
|---|---|---|

## Unexpected Learning
| Type | Finding | Implication |
|---|---|---|

## Improvement Target

## Variables
### Change (max 2)
### Keep Constant

## Next Improvement Hypothesis
> "If we [change X from A to B], then [metric Y] will [change], because [mechanism]."
Falsifying evidence:

## Next Validation Design
- Question:
- Method:
- Period:
- Success condition:
- Failure condition:

## Next Action
- Immediate action:
- Output to create today:
- What to measure:
- When to decide:
```
