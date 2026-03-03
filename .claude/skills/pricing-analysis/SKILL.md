---
name: pricing-analysis
description: Pricing analysis covering rail costs, competitor benchmarks, and unit economics modeling. Use when user says "pricing analysis", "compare pricing", "unit economics", or "what should we charge".
---

# /pricing-analysis — Pricing Analysis

## What This Does
Run a structured pricing analysis: gather costs, compare competitors, model scenarios, draft a recommendation.

## Process

1. **Ask:** Which rail or feature? What's the pricing question?

2. **Gather domain context:**
   - Read `Knowledge/Reference/payments-domain.md` for rail mechanics and costs
   - Read `Knowledge/Reference/banking-domain.md` for BaaS model context
   - Read `GOALS.md` for the loss leader strategy context

3. **Pull competitor data:**
   - Read `Knowledge/Research/competitors.md`
   - Read `Knowledge/Research/wire-pricing-benchmark.md` or `Knowledge/Research/Cross_Border_Payment_Provider_Pricing_Benchmark_2025.md` as relevant

4. **Model scenarios:**
   - Read `Workflows/pricing-analysis/workflow-spec.md` for the full process
   - Build 2-3 scenarios with revenue/cost projections
   - Model at current volume AND 10x scale
   - Factor in loss leader equation

5. **Draft memo:**
   - Use `Templates/pricing-memo.md`
   - Lead with recommendation
   - Include competitor table, unit economics, scenarios, risks

6. **Review:**
   - Apply `reviewers/finance.md` lens (unit economics)
   - Apply `reviewers/commercial.md` lens (competitive position)
   - Format for [CFO] — async-ready

7. **Output:**
   - Save to relevant `Projects/` folder or `_temp/`
