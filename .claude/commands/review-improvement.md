# Review Improvement

Use this command after an execution phase to extract learning and generate the next improvement hypothesis.

## Input

Ask the user for:

- Original hypothesis
- Execution results (with numbers where possible)
- Original success conditions
- Original failure conditions
- Execution period

## Process

1. Compare hypothesis with actual results.
2. Classify signals (strong/weak/neutral).
3. Identify correct and incorrect assumptions.
4. Identify unexpected learning.
5. Select 1-2 variables to change.
6. Generate next improvement hypothesis.

## Rules

- Change only 1-2 variables per cycle.
- Do not rationalize failures.
- Do not over-celebrate weak positives.
- Always connect learning to a next testable hypothesis.

## Output Format

```md
# Improvement Review

## Original Hypothesis

## Execution Period

## Results Summary

## Hypothesis vs Reality

| | Predicted | Actual |
|---|---|---|
| Primary metric | | |
| Secondary metric | | |
| Qualitative | | |

## Signal Classification

| Signal | Type | Implication |
|---|---|---|

## Correct Assumptions

## Incorrect Assumptions

## Unexpected Learning

## Improvement Target

## Variables

### Change (1-2 only)

### Keep Constant

## Next Improvement Hypothesis

> "If we [change X], then [outcome Y] will occur, because [reason Z]."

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
