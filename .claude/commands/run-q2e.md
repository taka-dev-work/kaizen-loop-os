# Run Kaizen Loop Workflow

Use this command when the user wants to process a theme through the full workflow:

```text
Question → Hypothesis → Validation → Decision → Execution → Improvement
```

## Input

Ask the user for:

- Theme
- Current situation
- Goal
- Constraints
- Available resources
- Deadline

## Process

1. Clarify the real question (Question Architect).
2. Define main hypotheses and counter-hypotheses (Hypothesis Critic).
3. Design a 7-day validation with success and failure conditions (Validation Designer).
4. Define 3 decision branches based on possible results (Decision Judge).
5. Create execution outputs and tasks (Execution Planner).
6. Define improvement variables for the next cycle (Improvement Analyst).

## Output Format

```md
# Kaizen Loop Output

## 0. Theme

## 1. Question

### Original Theme
### Real Decision Need
### Upgraded Question

## 2. Hypothesis

### Main Hypotheses
### Counter-Hypothesis
### Hidden Assumptions
### Priority Hypothesis

## 3. Validation

### Validation Question
### Test Design
### Success Conditions
### Failure Conditions
### Strong vs Weak Signals

## 4. Decision Branches

| Result | Signal | Direction |
|---|---|---|

## 5. Execution

### Goal
### Scope
### Required Outputs
### Tasks
### KPIs

## 6. Improvement

### Variables to Test Next
### Next Hypothesis

## Next Action

- Immediate action:
- Output to create today:
- What to measure:
- When to decide:
```
