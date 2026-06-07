# 06. Improvement Loop

## What is the Improvement Loop?

The Improvement Loop is the mechanism that transforms execution results back into better hypotheses. Without it, execution is a one-time event. With it, execution becomes a continuous cycle of learning.

```text
Execution Results
       ↓
   What happened?
       ↓
   What did we assume?
       ↓
   What was correct / incorrect?
       ↓
   What was unexpected?
       ↓
   What should we change?
       ↓
   Next Hypothesis
       ↓
   (Back to Validation)
```

## The One-Variable Rule

The single most important rule in the improvement loop:

**Change only 1-2 variables per cycle.**

If you change 5 things at once and results improve, you don't know which change worked. If results worsen, you don't know what caused it.

| Bad Practice | Good Practice |
|---|---|
| Change headline, price, target audience, channel, and offer simultaneously | Change only the headline; keep everything else constant |
| Run a new campaign with different creative, copy, and targeting | Test one new creative; keep copy and targeting identical |

## Signal Classification

Before deciding what to improve, classify your signals:

| Signal Type | Definition | Action |
|---|---|---|
| Strong positive | Results clearly exceeded success conditions | Continue; scale carefully |
| Weak positive | Results partially met success conditions | Improve before scaling |
| Neutral | Results neither confirm nor refute the hypothesis | Re-design the test |
| Weak negative | Results partially met failure conditions | Pivot one variable |
| Strong negative | Results clearly met failure conditions | Stop or major pivot |

## The Improvement Cycle

### Step 1: Review

Run `templates/improvement_template.md` or use the Improvement Analyst agent.

Ask:
- What were the actual results?
- What did we predict?
- Where did reality diverge from the hypothesis?

### Step 2: Classify

- What was correct?
- What was wrong?
- What was unexpected (positive or negative)?

### Step 3: Identify Variables

- What specific variable caused the gap?
- Is this variable changeable?
- What would happen if we changed only this variable?

### Step 4: Design Next Hypothesis

- State the improvement hypothesis clearly.
- Define what "better" means (quantitatively).
- Return to Validation Design.

## Common Improvement Mistakes

| Mistake | Why It's a Problem | Fix |
|---|---|---|
| Changing too many variables | Can't attribute results | Isolate one variable |
| Ignoring negative signals | Leads to scaling failures | Define failure conditions upfront |
| Overvaluing early positive signals | Premature scaling | Require consistent signals over time |
| Not logging execution | No data to improve from | Design execution logs before starting |
| Skipping the loop after one cycle | No compounding learning | Make the loop the default behavior |

## The Compounding Effect

Each loop cycle should produce:

1. A sharper question
2. A more accurate hypothesis
3. A faster validation
4. A more confident decision
5. A more efficient execution
6. A smaller gap between prediction and reality

After 3-5 loops on the same theme, your decision quality should be measurably higher.
