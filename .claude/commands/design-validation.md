# Design Validation

Use this command when the user has a hypothesis and needs to design a validation test.

## Input

Ask the user for:

- Hypothesis to test
- Target (users, market, context)
- Available resources (budget, time, team)
- Constraints
- Deadline for results

## Process

1. Confirm the hypothesis is specific and testable.
2. Design the smallest useful test.
3. Define success and failure conditions.
4. Classify strong vs weak signals.
5. Define what is out of scope.

## Rules

- Prefer 7-day validations.
- Do not design a test that requires building a full product.
- Always define failure conditions before starting.
- Sample size must be stated explicitly.

## Output Format

```md
# Validation Design

## Hypothesis Being Tested

## Validation Question

## Target

## Test Design

### Method
### Channel
### Period
### Sample Size

## Minimum Outputs Required

## Success Conditions

(Specific, measurable — e.g., "≥30% conversion rate")

## Failure Conditions

(Specific, measurable — e.g., "<10% conversion rate after 50 contacts")

## Strong Signals

## Weak Signals

## Out of Scope

## Execution Checklist

- [ ] Test setup complete
- [ ] Tracking in place
- [ ] Baseline measured
- [ ] Start date confirmed
- [ ] Review date confirmed

## Next Action

- Immediate action:
- What to set up today:
- When to review results:
```
