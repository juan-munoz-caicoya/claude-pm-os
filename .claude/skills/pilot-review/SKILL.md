---
name: pilot-review
description: Pilot review at planned checkpoints (early or go/no-go). Produces a recommendation with quantitative + qualitative evidence. Use when user says "pilot review", "review the pilot", "60-day check", "90-day go/no-go", or "should we kill this pilot".
---

# /pilot-review — Pilot Checkpoint Review

## What This Does
Run a structured review of a pilot at a planned checkpoint. Produce a recommendation (Continue / Adjust / Pause at early checkpoints, or Proceed to GA / Iterate / Kill at go/no-go) backed by quantitative and qualitative evidence.

## Process

1. **Ask:**
   - Which pilot to review?
   - Which checkpoint — early (e.g., 30–60 days) or go/no-go (e.g., 90 days)?

2. **Gather context:**
   - Read the relevant `Projects/[pilot]/` folder for original success criteria, scope, and recent updates
   - Read `GOALS.md` for strategic context — does this pilot still serve a top priority?
   - Identify which checkpoint framework applies (early or go/no-go)

3. **Pull the data:**
   - Quantitative: adoption, engagement, volume, revenue impact, satisfaction
   - Qualitative: at least 3 customer quotes representing the range of sentiment
   - Unit economics: cost to serve, marginal cost at 10x
   - If data is missing, ask the user — don't fabricate

4. **Draft using template:**
   - Use `Templates/pilot-results.md`
   - Lead with the recommendation
   - Tie every claim back to data
   - Frame setbacks as learning, not failure

5. **Review through lenses:**
   - `reviewers/executive.md` — is the recommendation defensible at leadership level?
   - `reviewers/commercial.md` — if proceeding, can sales pitch this?
   - `reviewers/finance.md` — do the economics work at scale?

6. **Output:**
   - Save to relevant `Projects/[pilot]/` folder
   - Prompt to log the decision in the project's `decision-log.md`

## Checkpoint Frameworks

**Early checkpoint (typically 30–60 days) — Continue / Adjust / Pause:**
- Adoption % vs. target
- Engagement depth (daily/weekly active, depth of use)
- Qualitative themes (what customers say unprompted)
- Operational load (support burden, ops overhead)
- Technical stability (incidents, error rates)

**Go/No-Go checkpoint (typically 90 days) — Proceed to GA / Iterate / Kill:**
- Quantitative: adoption, usage, volume, revenue, satisfaction
- Qualitative: top 3 themes, customer quotes representing the range of sentiment, internal sentiment
- Unit economics: cost to serve, marginal cost at 10x, revenue per customer
- Recommendation: Proceed to GA / Iterate / Kill — with kill criteria if iterating

## Critical Rules
- Always reference the original success criteria. If we're moving the goalposts, say so explicitly.
- Include at least 3 customer quotes — one positive, one critical, one surprising.
- Be honest about what didn't work — high-agency framing, not blame.
- For kill recommendations: explicitly document what we learned. This is valuable data.

## Quality Checks
- [ ] Original success criteria referenced — are we measuring what we said we'd measure?
- [ ] Data supports the recommendation (not just vibes)
- [ ] Customer quotes included (at least 3)
- [ ] Unit economics assessed (even rough estimates)
- [ ] Clear next steps with owners and timelines
- [ ] Kill criteria addressed: should we continue or stop?
