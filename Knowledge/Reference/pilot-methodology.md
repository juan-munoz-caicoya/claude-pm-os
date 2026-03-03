Last updated: 2026-02-15

# Pilot Methodology

Reference for how [COMPANY] runs product pilots. Used by the `/pilot-review` skill and referenced during go/no-go decisions.

## Pilot Setup

- **Sales-led, small cohorts** — <20 customers per pilot, tightly scoped
- **Set success metrics before launch** — define what "working" looks like upfront
- **Time-bound** — max 90 days, with clear go/no-go criteria at milestones
- **60-day and 90-day checkpoints** — formal reviews at each

## Success Signals

- Active daily/weekly use (not just account creation — ongoing engagement)
- Customer feedback validates the pain we're solving
- Clear ROI (for the customer, not just for [COMPANY])
- No major operational or compliance blockers
- Willingness to pay or expand (if applicable)

## Kill Signals

- Weak usage despite active support and outreach
- Wrong solution — customers want something different than what we built
- Too costly to scale (unit economics don't work at 10x current volume)
- Legal or compliance blockers that can't be resolved in reasonable time
- Customer churn or disengagement despite onboarding support

## 60-Day Review Framework

At 60 days, assess:

1. **Adoption:** What % of pilot cohort is actively using the feature? Weekly? Daily?
2. **Engagement depth:** Are they using the core flow, or just poking around?
3. **Qualitative signal:** What are the top 3 themes from customer conversations? Any quotes that show genuine enthusiasm?
4. **Operational load:** How much manual support is the feature requiring?
5. **Technical stability:** Any recurring bugs, edge cases, or performance issues?

**Decision:** Continue as-is / Adjust scope or targeting / Pause and investigate

## 90-Day Review Framework (Go/No-Go)

At 90 days, the full go/no-go assessment:

1. **Quantitative**
   - Adoption rate (% of cohort)
   - Usage frequency (daily/weekly/monthly)
   - Transaction volume or key action count
   - Revenue impact (if applicable)
   - NPS or satisfaction score

2. **Qualitative**
   - Top 3 customer themes (positive and negative)
   - Customer quotes — at least 3 that represent the range of sentiment
   - Internal team sentiment (ops, eng, CS)

3. **Unit economics**
   - Cost to serve per customer
   - Marginal cost at 10x scale
   - Revenue per customer (if applicable)

4. **Recommendation**
   - **Proceed to GA:** Strong signals across quant + qual, economics work
   - **Iterate:** Promising signal but needs changes — specify what and why
   - **Kill:** Weak signal, wrong solution, or economics don't work — be honest

## Reporting

After any pilot review, log the recommendation and outcome in the project's `decision-log.md`.

## Key Principle

Pilots are for learning, not for proving you were right. Frame results as "what we learned" — even kills are valuable data. High-agency teams run more pilots, not fewer, because they're not afraid to learn fast.
