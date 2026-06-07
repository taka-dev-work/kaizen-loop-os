# Output: EC Growth Strategy

## Phase 2: Hypothesis

### Main Hypothesis 1
> "If we display shipping cost on the product page (before cart), then cart abandonment will decrease by at least 5 percentage points within 14 days, because customers currently experience a negative surprise at checkout when they see unexpected shipping costs."

### Main Hypothesis 2
> "If we introduce a free shipping threshold at ¥8,000 (matching our average order value), then cart abandonment will decrease and average order value will remain stable or increase within 14 days."

### Counter-Hypothesis
> "The cart abandonment increase is NOT primarily caused by shipping costs, but by the competitor's promotional campaign drawing comparison shoppers who were never going to convert. If true, addressing shipping cost visibility will have minimal impact."

### Hidden Assumptions

- Customers are reading shipping cost information at checkout (not ignoring it)
- The abandonment increase correlates with users who reached checkout but didn't purchase (not earlier drop-offs)
- Our traffic quality has not changed (same intent mix as before)

### Bias Risks

- **Confirmation bias:** We may be overweighting the shipping cost hypothesis because it feels controllable. The counter-hypothesis (competitor campaign effect) is less actionable, so we're motivated to dismiss it.
- **Recency bias:** Competitor launched last month — but abandonment data should be checked week-by-week to verify the correlation.

### Highest-Priority Hypothesis to Test

**Hypothesis 1** — It requires only a UI change (no pricing change), can be A/B tested quickly, and directly addresses the most likely friction point.

---

## Phase 3: Validation Design

### Validation Question
Does showing shipping cost on the product page reduce cart abandonment rate?

### Target
- Users who view product pages and add to cart
- Sample: 500 sessions per variant (1,000 total)
- Recruitment: organic traffic, no paid amplification during test

### Test Design
- Method: A/B test
- Variant A (control): Current product page (no shipping cost shown)
- Variant B (test): Product page with shipping cost displayed below "Add to Cart" button
- Channel: All organic product page traffic
- Setup time: 2 days (developer)

### Period
- Duration: 14 days
- Minimum sessions before review: 1,000 per variant

### Success Conditions
- Cart abandonment rate in Variant B ≤ 72% (vs current 79%) — a 7+ point improvement
- No statistically significant decrease in add-to-cart rate (within ±2%)
- Average order value unchanged (±5%)

### Failure Conditions
- Cart abandonment rate in Variant B ≥ 77% (less than 2 point improvement after 1,000 sessions per variant)
- Add-to-cart rate drops by more than 5% (showing the information is creating earlier friction)

### Strong Signals
- Variant B cart abandonment drops to ≤70% → strong confirmation, roll out immediately
- Add-to-cart rate is unchanged or improves in Variant B

### Weak Signals
- 3-6 point improvement → improve before full rollout (test messaging or placement)
- Mixed results by device (mobile vs desktop behave differently)

---

## Phase 4: Decision Branches

| Result | Signal | Decision |
|---|---|---|
| ≥7 point improvement in abandonment | Strong positive | Roll out to all product pages |
| 3-6 point improvement | Weak positive | Improve placement/messaging and retest |
| <2 point improvement | Negative | Test Hypothesis 2 (free shipping threshold) |
| Add-to-cart rate drops >5% | Negative side effect | Stop test; investigate earlier funnel friction |

---

## Next Action

- **Immediate action:** Pull week-by-week abandonment data to verify timing correlation with competitor launch
- **Output to create today:** A/B test spec document for developer
- **What to measure:** Cart abandonment rate by variant, add-to-cart rate, average order value
- **When to decide:** 14 days after test launch (minimum 1,000 sessions per variant)
