# 04. Agent Architecture

## Why Multi-Agent?

Running all phases through a single agent produces generic outputs. Separating roles enforces:

- **Specialization:** Each agent focuses on one type of thinking.
- **Tension:** The Hypothesis Critic challenges the Question Architect's framing.
- **Quality gates:** The Decision Judge cannot proceed without validation data.
- **Auditability:** Each phase produces a distinct output that can be reviewed.

## Agent Overview

```text
┌─────────────────────────────────────────────────┐
│                  Orchestrator                    │
│  (Phase routing, output integration, scope guard)│
└──────┬─────────────────────────────────────┬────┘
       │                                     │
  ┌────▼─────┐   ┌──────────┐   ┌───────────▼──┐
  │ Question │→  │Hypothesis│→  │  Validation  │
  │Architect │   │ Critic   │   │  Designer    │
  └──────────┘   └──────────┘   └──────┬───────┘
                                        │
                 ┌──────────┐   ┌───────▼──────┐
                 │Improvement│← │  Decision    │
                 │ Analyst  │   │  Judge       │
                 └────┬──────┘  └──────┬───────┘
                      │                │
                      └───── ← ────────┘
                          Execution
                          Planner
```

## Agent Details

### Orchestrator
- **File:** `.claude/agents/orchestrator.md`
- **Role:** Controls phase flow, routes requests, integrates outputs
- **Key rule:** Does not produce content — only routes and integrates

### Question Architect
- **File:** `.claude/agents/question-architect.md`
- **Role:** Upgrades vague questions into testable, decision-ready questions
- **Key rule:** Must output an "Upgraded Question" before passing to Hypothesis Critic

### Hypothesis Critic
- **File:** `.claude/agents/hypothesis-critic.md`
- **Role:** Generates and stress-tests hypotheses
- **Key rule:** Must always produce at least one counter-hypothesis

### Validation Designer
- **File:** `.claude/agents/validation-designer.md`
- **Role:** Designs the smallest useful test with explicit success/failure conditions
- **Key rule:** Validation must be completable within a defined time period

### Decision Judge
- **File:** `.claude/agents/decision-judge.md`
- **Role:** Interprets validation data and decides next direction
- **Key rule:** Must provide a counter-interpretation before reaching a conclusion

### Execution Planner
- **File:** `.claude/agents/execution-planner.md`
- **Role:** Converts decisions into tasks, deadlines, and KPIs
- **Key rule:** Tasks must have completion criteria; KPIs must be measurable

### Improvement Analyst
- **File:** `.claude/agents/improvement-analyst.md`
- **Role:** Extracts learning, identifies variables to change, creates next hypothesis
- **Key rule:** Change only 1-2 variables per improvement cycle

## How to Use Agents in Claude Code

Reference agents as subagents in your `.claude/commands/` files:

```md
Use the Question Architect agent to upgrade this question first,
then pass the result to the Hypothesis Critic.
```

Or invoke them directly:

```bash
# In Claude Code
Use agents/question-architect.md to process this input.
```
