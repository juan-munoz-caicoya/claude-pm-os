# Pricing Memo: [Feature / Product / Tier Name]

**Date:** YYYY-MM-DD | **DRI:** [PM Name] | **Status:** Draft / In Review / Approved

---

## Context & Decision Needed

> [2-3 sentences. What pricing question are we answering? Why now?]

## Current Pricing

| Item | Current Price | Cost to Serve | Margin | Notes |
| --- | --- | --- | --- | --- |
| | | | | |

## Competitor Comparison

<!-- Replace these example competitor rows with your actual direct competitors. -->

| Competitor | Price | Other Fees / Notes |
| --- | --- | --- |
| [Competitor A] | | |
| [Competitor B] | | |
| [Competitor C] | | |

## Unit Economics

<!-- "Unit" can be transaction, user, seat, request, order — whatever your business measures. -->

| Item | Monthly Volume | Revenue per Unit | Cost per Unit | Net Margin | Annual Impact |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

**Assumptions:** [State key assumptions — volume projections, cost structure, mix]

## Scenarios

| Scenario | Description | Revenue Impact | Customer Impact | Risk |
| --- | --- | --- | --- | --- |
| A: [Name] | | | | |
| B: [Name] | | | | |
| C: [Name] | | | | |

## Recommendation

> [Clear recommendation — which scenario and why. Lead with the decision, not the analysis.]

**Strategic impact:** [If this is a loss leader or strategic price point, show the funnel from pricing decision to the outcome you care about — retention, conversion, expansion, market share.]

**Partner / approval implications:** [Does this require sign-off from a partner, regulator, or internal stakeholder? Timeline?]

## Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| | | | |

## Next Steps

| Action | Owner | Deadline |
| --- | --- | --- |
| | | |

---

## Instructions for Claude

When running `/pricing-analysis`:
1. Ask which feature/product/tier to analyze and what specific pricing question to answer
2. Read `Knowledge/Reference/domain-knowledge.md` (or equivalent) for cost structure and pricing mechanics
3. Read `Knowledge/Research/competitors.md` for competitor pricing
4. Read `GOALS.md` for strategic context (is this pricing optimizing for revenue, adoption, retention, or something else?)
5. Draft using this template with real numbers where available, flagged estimates where not
6. Run through `reviewers/finance.md` lens (unit economics) and `reviewers/commercial.md` lens (competitive position)
7. Format for async leadership review — no surprises in meetings
