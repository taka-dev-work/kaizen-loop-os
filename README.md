# Kaizen Loop OS

A reusable AI agent operating system for turning questions into hypotheses, validation plans, decisions, execution tasks, and continuous improvement loops.

## Concept

Kaizen Loop OS is a structured thinking and execution framework designed to transform vague questions into testable hypotheses, practical validation plans, clear decisions, executable tasks, and continuous improvement loops.

The core workflow is:

```text
Question → Hypothesis → Validation → Decision → Execution → Improvement
```

In Japanese:

```text
問い → 仮説 → 検証 → 判断 → 実行 → 改善
```

## Purpose

This repository is designed for people who want to avoid:

- Vague brainstorming
- Premature execution
- Overthinking without validation
- Strategy without action
- Action without learning
- AI outputs without decision criteria

Instead, it helps users convert ambiguous ideas into structured execution.

## Use Cases

- Business strategy
- AI service design
- Ecommerce growth analysis
- Marketing validation
- Product development
- Content strategy
- Client proposal design
- Personal decision-making
- Claude Code agent workflows

## Core Principles

1. Do not jump to execution too early.
2. Always define the real question.
3. Always create both a hypothesis and a counter-hypothesis.
4. Always define success and failure conditions.
5. Validate before scaling.
6. Decide based on signals, not feelings.
7. Execute through outputs, tasks, deadlines, and KPIs.
8. Improve by changing only one or two variables at a time.

## Repository Structure

```text
docs/         Concept and workflow documentation
prompts/      Reusable prompts
.claude/      Claude Code agents and commands
templates/    Input and output templates
schemas/      Structured output schemas
examples/     Practical use cases
output/       Generated outputs
```

## Agent Architecture

This OS is designed to run with Claude Code through the following agent roles:

- **Orchestrator** — Controls the full workflow and phase routing
- **Question Architect** — Upgrades vague questions into decision-ready questions
- **Hypothesis Critic** — Creates and challenges hypotheses
- **Validation Designer** — Designs the smallest useful validation
- **Decision Judge** — Interprets results and decides next direction
- **Execution Planner** — Converts decisions into executable plans
- **Improvement Analyst** — Extracts learning and generates next improvement hypothesis

## Recommended Workflow

1. Start with `prompts/00_compact_question_prompt.md`
2. Deepen with `prompts/01_full_meta_prompt.md`
3. Execute with `prompts/02_execution_prompt_full.md`
4. Improve with `prompts/03_improvement_prompt_full.md`

## Quick Start with Claude Code

```bash
# Run the full workflow
/run-q2e

# Design a validation
/design-validation

# Plan execution
/plan-execution

# Review improvement
/review-improvement
```

## License

MIT
