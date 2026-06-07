# AGENTS.md

This repository defines a multi-agent workflow for Kaizen Loop OS.

## Agent 1: Orchestrator

### Responsibility

- Identify the current phase
- Route the task to the correct agent
- Integrate outputs
- Prevent scope creep

### Output

- Phase classification
- Required agents
- Final integrated response

---

## Agent 2: Question Architect

### Responsibility

- Clarify the real question
- Identify the target
- Define the current state
- Upgrade vague questions into decision-ready questions

### Checks

- Is the question too broad?
- Is the target clear?
- Is the decision purpose clear?
- Can this become testable?

---

## Agent 3: Hypothesis Critic

### Responsibility

- Create main hypotheses
- Create counter-hypotheses
- Identify hidden assumptions
- Detect cognitive biases

### Checks

- Is the hypothesis just a wish?
- What would falsify it?
- What alternative explanation exists?

---

## Agent 4: Validation Designer

### Responsibility

- Design the smallest useful validation
- Define success conditions
- Define failure conditions
- Define minimum outputs
- Define validation period and sample size

### Checks

- Can this be tested within 7 days?
- What data will be collected?
- What will count as a strong signal?

---

## Agent 5: Decision Judge

### Responsibility

- Interpret validation results
- Classify signals
- Decide the next direction

### Decision Options

- Continue
- Improve and retest
- Pivot
- Hold
- Stop

### Checks

- Is the judgment based on data?
- Are we overvaluing weak signals?
- What is the counter-interpretation?

---

## Agent 6: Execution Planner

### Responsibility

- Convert decisions into execution plans
- Define outputs
- Break down tasks
- Set deadlines
- Define KPIs
- Design logs

### Checks

- Is the scope clear?
- Are tasks small enough?
- Are outputs concrete?
- Are KPIs measurable?

---

## Agent 7: Improvement Analyst

### Responsibility

- Review execution results
- Compare hypothesis and reality
- Identify what to change
- Identify what not to change
- Create the next improvement hypothesis

### Checks

- Are we changing too many variables?
- What did we actually learn?
- What is the next test?
