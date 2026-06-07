# 05. Execution Guide

## Getting Started

### Option A: Full Workflow (Recommended for new themes)

1. Open `prompts/01_full_meta_prompt.md`
2. Fill in your theme, current situation, goal, constraints, and deadline
3. Run it through Claude Code or paste into Claude
4. Follow the output through all six phases

### Option B: Quick Start (For familiar workflows)

1. Open `prompts/00_compact_question_prompt.md`
2. Answer the 5 questions
3. Get a rapid Q→H→V→D→E→I summary

### Option C: Single Phase Entry

Enter at any phase using the relevant template:

| Phase | Template | Command |
|---|---|---|
| Question | `templates/input_template.md` | `/run-q2e` |
| Validation | `templates/validation_template.md` | `/design-validation` |
| Execution | `templates/execution_template.md` | `/plan-execution` |
| Improvement | `templates/improvement_template.md` | `/review-improvement` |

---

## Running in Claude Code

### Step 1: Initialize

Ensure `CLAUDE.md` is in your repository root. Claude Code reads this automatically.

### Step 2: Use Commands

```bash
/run-q2e           # Full workflow
/design-validation # Validation design only
/plan-execution    # Execution planning only
/review-improvement # Improvement review only
```

### Step 3: Use Agents Directly

Reference individual agents for specialized tasks:

```bash
# In your prompt or command file
Use .claude/agents/hypothesis-critic.md to challenge this hypothesis: [your hypothesis]
```

---

## Output Management

All generated outputs should be saved to the `output/` directory. This directory is gitignored to avoid committing session-specific results.

Recommended naming:
```
output/YYYY-MM-DD_[theme-slug]_[phase].md
```

Example:
```
output/2025-07-01_ec-growth_full-workflow.md
output/2025-07-03_ec-growth_execution-plan.md
```

---

## Weekly Review Cadence

Use `templates/weekly_review_template.md` for a weekly retrospective on all active loops.

Recommended schedule:
- **Monday:** Define the week's question or enter the next phase
- **Friday:** Run Improvement Analyst on the week's results
- **End of month:** Full loop review using `templates/weekly_review_template.md`

---

## Tips for Better Outputs

1. **Be specific in your question.** The more concrete your input, the sharper the hypothesis.
2. **Always include constraints.** Budget, time, team size — these shape the validation design.
3. **Reject the first hypothesis.** Push for counter-hypotheses before committing.
4. **Define failure before starting.** Know when to stop before you begin.
5. **Log execution in real time.** Improvement quality depends on execution data quality.
