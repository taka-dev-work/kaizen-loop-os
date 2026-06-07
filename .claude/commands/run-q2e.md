# Run Kaizen Loop Workflow

**Source of truth:** `prompts/01_full_meta_prompt.md`

Use this command when the user wants to process a theme through the full workflow:

```text
Question → Hypothesis → Validation → Decision → Execution → Improvement
問い → 仮説 → 検証 → 判断 → 実行 → 改善
```

## When to Use

- User has a theme or question and wants structured strategic reasoning
- User needs to design a hypothesis, validation, and execution plan from scratch
- User wants the complete 6-phase output

For quick screening only → use `prompts/00_compact_question_prompt.md` instead.

## Input to Collect

Ask the user for:

1. Theme (what are you thinking about?)
2. Current situation (what is actually happening now — with numbers)
3. Goal (what does success look like — specific and measurable)
4. Resources available (budget, time, team, tools)
5. Constraints (what you cannot do or change)
6. Deadline (when must the decision be made)
7. Existing hypotheses (optional — will be challenged)
8. Prior validation data (optional)

## Process

Follow all 6 STEPs defined in `prompts/01_full_meta_prompt.md`:

1. **STEP 1: Question Definition** — Upgrade the theme into a decision-ready question
2. **STEP 2: Hypothesis Design** — Generate main hypotheses, counter-hypothesis, hidden assumptions, bias checks
3. **STEP 3: Validation Design** — Design the smallest test with success and failure conditions
4. **STEP 4: Decision Design** — Define 3 decision branches based on possible results
5. **STEP 5: Execution Design** — Create outputs, tasks, KPIs, and execution log
6. **STEP 6: Improvement Design** — Define variables to test in the next cycle

## Output Format

```md
# Kaizen Loop Output

## 0. Theme

## STEP 1: Question
### Original Theme
### Problem With Current Framing
### Real Decision Need
### Upgraded Question

## STEP 2: Hypothesis
### Main Hypotheses
### Counter-Hypothesis
### Hidden Assumptions
### Bias Checks
### Priority Hypothesis

## STEP 3: Validation
### Validation Question
### Test Design
### Success Conditions
### Failure Conditions
### Strong vs Weak Signals

## STEP 4: Decision Branches
| Result | Signal | Direction |
|---|---|---|

## STEP 5: Execution
### Goal
### Scope (Do / Do Not Do)
### Required Outputs
### Tasks
### KPIs

## STEP 6: Improvement
### Variables to Change (max 2)
### Variables to Keep
### Next Improvement Hypothesis

## Next Action
- Immediate action:
- Output to create today:
- What to measure:
- When to decide:
```
