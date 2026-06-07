# Plan Execution

**Source of truth:** `prompts/02_execution_prompt_full.md`

Use this command when a decision has been made and needs to be converted into a concrete execution plan.

## When to Use

- User has made a clear decision (Continue / Improve / Pivot)
- User needs to translate the decision into tasks, outputs, schedule, and KPIs
- User needs an execution log design for tracking progress

Do NOT use this command if the decision has not been made yet — return to `/run-q2e` or `/design-validation` first.

## Input to Collect

Ask the user for:

1. The decision that was made (what are we executing?)
2. Goal of this execution phase (what does success look like — measurable)
3. Resources available (time, budget, team, tools)
4. Constraints (what cannot change, what is explicitly out of scope)
5. Deadline (start date and end date)

## Process

Follow `prompts/02_execution_prompt_full.md` in full:

1. Confirm execution prerequisites (decision is clear, resources confirmed, scope agreed)
2. Define execution goal in one sentence
3. Design scope: what we DO and explicitly what we DO NOT DO
4. Define required outputs with completion criteria
5. Break tasks into 60-120 minute units
6. Assign priority (P1 / P2 / P3)
7. Set KPIs across 3 layers: Action KPI / Response KPI / Outcome KPI
8. Design execution log (daily fields)
9. Separate AI tasks from human decisions
10. Define risks and execution stop conditions

## Rules

- Manage work by outputs, not vague activities.
- Tasks must have completion criteria (third-party verifiable).
- KPIs must have numeric targets.
- "Do not do" items must include a reason.
- Variables to change per improvement cycle: maximum 2.

## Output Format

```md
# Execution Plan

## Decision

## Execution Goal

## Prerequisites Check
| Item | Status |
|---|---|

## Scope
### Do
### Do Not Do

## Required Outputs
| # | Output | Completion Criteria | Owner | Due |
|---|---|---|---|---|

## Task Breakdown
| # | Task | Time | Deadline | Done When |
|---|---|---|---|---|

## Priority (P1/P2/P3)

## KPIs
### Action KPIs
### Response KPIs
### Outcome KPIs

## AI vs Human Split
| Task | AI | Human |
|---|---|---|

## Execution Log (daily)
Date:
Tasks completed:
Blockers:
Metrics:
Decisions made:
Tomorrow P1:

## Risks and Stop Conditions

## Next Action
- Start today:
- First output due:
- First KPI checkpoint:
```
