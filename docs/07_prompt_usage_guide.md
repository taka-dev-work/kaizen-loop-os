# 07. Prompt Usage Guide

This guide explains which prompt to use for each situation, and how each prompt file is structured.

---

## Prompt Files Overview

| File | Purpose | When to Use |
|---|---|---|
| `prompts/00_compact_question_prompt.md` | Quick full-loop screening | Fast decision support; early-stage themes |
| `prompts/01_full_meta_prompt.md` | Complete 6-phase strategic workflow | Deep analysis; first-time through a new question |
| `prompts/02_execution_prompt_full.md` | Execution planning only | After a decision is made |
| `prompts/03_improvement_prompt_full.md` | Post-execution improvement design | After execution results are available |
| `prompts/04_claude_code_bootstrap_prompt.md` | Repository initialization | Starting a new Claude Code session |

---

## Decision Tree: Which Prompt to Use

```
Do you have execution results to review?
  → YES: Use prompts/03_improvement_prompt_full.md

Have you made a decision and need to plan execution?
  → YES: Use prompts/02_execution_prompt_full.md

Do you need deep strategic reasoning (hypothesis → validation → decision)?
  → YES: Use prompts/01_full_meta_prompt.md

Do you need a quick screening or one-pass full-loop output?
  → YES: Use prompts/00_compact_question_prompt.md
```

---

## Prompt 00: Compact Question Prompt

**File:** `prompts/00_compact_question_prompt.md`

**What it does:**
Takes a theme and produces a quick, structured full-loop output covering all phases in compressed form.

**Sections it covers:**

1. テーマの診断 (Theme diagnosis)
2. 本当の問い (Upgraded question)
3. 主仮説と反対仮説 (Main and counter-hypothesis)
4. 7日以内の最小検証アクション (Minimum validation in 7 days)
5. 成功条件・失敗条件 (Success and failure conditions)
6. 判断分岐 (Decision branches)
7. 次に配分すべきリソース (Resource allocation)
8. 成果物・タスク・KPI (Outputs, tasks, KPIs)
9. 実行後に変えること・変えないこと (Variables to change/keep)
10. 次の1アクション (Next action)

**Best for:**
- Weekly strategy reviews
- Quick hypothesis screening
- When you want a full loop output without deep per-phase analysis

---

## Prompt 01: Full Meta Prompt

**File:** `prompts/01_full_meta_prompt.md`

**What it does:**
Runs a complete 6-STEP structured analysis from question to improvement design.

**Steps it covers:**

| STEP | Phase | Output |
|---|---|---|
| STEP 1 | Question Definition | Upgraded question, decision need |
| STEP 2 | Hypothesis Design | Hypotheses, counter-hypothesis, bias checks |
| STEP 3 | Validation Design | Test design, success/failure conditions |
| STEP 4 | Decision Design | 3 decision branches, counter-interpretation |
| STEP 5 | Execution Design | Outputs, tasks, KPIs, AI/human split |
| STEP 6 | Improvement Design | Variables, next hypothesis, next validation |

**Best for:**
- New strategic questions
- Decisions with significant consequences
- When you want to challenge your own assumptions rigorously
- Building a complete execution-ready plan from scratch

**Important:**
- Every STEP must be completed in order.
- STEP 5 (Execution) runs only after STEP 4 (Decision) is clear.
- STEP 6 (Improvement) runs only after STEP 5 (Execution) produces results.

---

## Prompt 02: Execution Prompt (Full)

**File:** `prompts/02_execution_prompt_full.md`

**What it does:**
Takes a decision as input and produces a complete execution plan — no re-deliberation on the decision itself.

**Sections it covers:**

| Section | Content |
|---|---|
| 実行前提の整理 | Prerequisites check |
| 実行ゴールの明確化 | Execution goal in one sentence |
| スコープ設計 | Do / Do Not Do |
| 成果物定義 | Required outputs with completion criteria |
| 実行タスク分解 | Tasks in 60-120 min units |
| 優先順位設計 | P1 / P2 / P3 |
| 実行スケジュール | Weekly plan |
| KPI設計 | Action / Response / Outcome KPIs |
| 実行ログ設計 | Daily log fields |
| AI活用設計 | AI vs human split |
| リスクと失敗条件 | Risks and stop conditions |
| 実行中の判断ルール | In-execution decision rules |
| 実行後の改善接続 | Handoff to improvement phase |

**Best for:**
- Starting an execution sprint after a decision is made
- Teams or solo operators who need clear, actionable tasks with KPIs
- Situations where scope creep is a risk

**Important:**
- Do not use this prompt before a decision is made.
- The prompt explicitly excludes hypothesis-level re-thinking.
- KPIs must have numeric targets — "improve" is not a KPI.

---

## Prompt 03: Improvement Prompt (Full)

**File:** `prompts/03_improvement_prompt_full.md`

**What it does:**
Takes execution results as input and produces a structured improvement analysis with the next hypothesis and validation design.

**Sections it covers:**

| Section | Content |
|---|---|
| 実行結果の整理 | Execution results summary |
| 仮説と現実の比較 | Hypothesis vs reality table |
| シグナル分類 | Signal level classification |
| 正しかった前提 | Confirmed assumptions |
| 間違っていた前提 | Refuted assumptions with root causes |
| 予測しなかった発見 | Unexpected learning |
| 改善ターゲットの特定 | Highest-leverage variable |
| 変数の設計 | Change / Keep constant (max 2 changes) |
| 次の改善仮説 | Next hypothesis in If/Then/Because form |
| 次の検証デザイン | Next minimum viable test |

**Best for:**
- End-of-sprint retrospectives
- When results were mixed and you need to identify what to improve
- When you want to generate the next loop's hypothesis from real data

**The One-Variable Rule:**
Always change a maximum of 2 variables per improvement cycle. Changing more makes it impossible to attribute results to a cause.

---

## Prompt Phase Map

```
START
  ↓
[New theme or question]
  ↓ Use: 01_full_meta_prompt.md (STEP 1-3)
  ↓
[Validation runs]
  ↓
[Results available]
  ↓ Use: 01_full_meta_prompt.md (STEP 4) OR review manually
  ↓
[Decision made]
  ↓ Use: 02_execution_prompt_full.md
  ↓
[Execution runs]
  ↓
[Execution results available]
  ↓ Use: 03_improvement_prompt_full.md
  ↓
[Next hypothesis generated]
  ↓ Return to validation phase (STEP 3 of 01_full_meta_prompt.md)
  ↓
[Loop continues]
```

---

## Claude Code Command Mapping

| Claude Code Command | Prompt Referenced |
|---|---|
| `/run-q2e` | `prompts/01_full_meta_prompt.md` (full 6-phase) |
| `/design-validation` | `prompts/01_full_meta_prompt.md` STEP 3 |
| `/plan-execution` | `prompts/02_execution_prompt_full.md` |
| `/review-improvement` | `prompts/03_improvement_prompt_full.md` |
