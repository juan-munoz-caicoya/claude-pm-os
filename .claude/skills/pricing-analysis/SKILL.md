---
name: pricing-analysis
description: Pricing analysis covering cost structure, competitor benchmarks, and unit economics modeling. Use when user says "pricing analysis", "compare pricing", "unit economics", or "what should we charge".
---

# /pricing-analysis — Pricing Analysis

## What This Does
Run a structured pricing analysis: gather costs, compare competitors, model scenarios, draft a recommendation.

## Process

1. **Ask:** Which feature/product/tier? What's the pricing question?

2. **Gather domain context:**
   - Read `Knowledge/Reference/domain-knowledge.md` for cost mechanics and any partner/vendor economics
   - Read `GOALS.md` for strategic context (is this optimizing for revenue, adoption, retention, or share?)

3. **Pull competitor data:**
   - Read `Knowledge/Research/competitors.md` for competitor pricing
   - Read any pricing-specific research files in `Knowledge/Research/`

4. **Model scenarios:**
   - Build 2-3 scenarios with revenue/cost projections
   - Calculate unit economics per scenario
   - Model at current volume AND at 10x scale
   - If this is a strategic price point (loss leader, anchor, premium tier), show the funnel to the outcome you actually care about

5. **Draft memo:**
   - Use `Templates/pricing-memo.md`
   - Lead with recommendation
   - Include competitor table, unit economics, scenarios, risks

6. **Review:**
   - Apply `reviewers/finance.md` lens (unit economics)
   - Apply `reviewers/commercial.md` lens (competitive position)
   - Format for async leadership review

7. **Output:**
   - Save to relevant `Projects/` folder or `_temp/`
   - Flag any partner/vendor/regulator approvals required and timeline

## Quality Checks
- [ ] Recommendation is clear and specific (not "it depends")
- [ ] All cost figures have sources or are flagged as estimates
- [ ] Competitor comparison uses current data
- [ ] Strategic-price-point logic shows the funnel to the outcome that justifies it
- [ ] Partner/vendor/regulator approval requirements are flagged
