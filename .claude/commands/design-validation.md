# Design Validation

**Source of truth:** `prompts/01_full_meta_prompt.md` — STEP 3: Validation Design

Use this command when the user has a hypothesis and needs to design a validation test.

## When to Use

- User has a clear, testable hypothesis
- User needs to design a minimum viable test with success and failure conditions
- User wants to define what counts as a strong signal vs a weak signal before running the test

## Input to Collect

Ask the user for:

1. Hypothesis to test (in the form: "If X, then Y, because Z")
2. Target (who or what is being tested)
3. Resources available (budget, time, team)
4. Constraints (what cannot be changed or is out of scope)
5. Deadline for results

## Process

Follow STEP 3 from `prompts/01_full_meta_prompt.md`:

1. Confirm the hypothesis is specific and testable (not a wish)
2. Design the smallest useful test
3. Define success conditions (measurable, agreed before the test starts)
4. Define failure conditions (measurable, agreed before the test starts)
5. Classify strong vs weak signals
6. Define scope explicitly (what this test does NOT answer)

## Rules

- Prefer 7-day validations. Maximum 14 days for first cycle.
- Do not design a test that requires building a full product first.
- Success AND failure conditions must be defined before the test begins — not after.
- Sample size must be stated explicitly.
- Minimum signal thresholds:
  - Interviews: 5 minimum before any conclusion
  - Behavioral data: 50 events minimum
  - Pre-sales: contact ≥10 prospects before concluding

## Output Format

```md
# Validation Design

## Hypothesis Being Tested
> "If [X], then [Y], because [Z]."

## Validation Question

## Target
- Who:
- Sample size:
- Recruitment method:

## Test Design
- Method:
- Channel:
- Materials needed:
- Setup time:

## Period
- Start:
- End:
- Duration:

## Success Conditions
| Condition | Threshold | Measurement Method |
|---|---|---|

## Failure Conditions
| Condition | Threshold | Measurement Method |
|---|---|---|

## Strong Signals

## Weak Signals

## Out of Scope

## Execution Checklist
- [ ] Hypothesis agreed
- [ ] Target defined
- [ ] Materials ready
- [ ] Tracking in place
- [ ] Success/failure conditions agreed
- [ ] Review date confirmed

## Next Action
- Immediate action:
- What to set up today:
- When to review results:
```
