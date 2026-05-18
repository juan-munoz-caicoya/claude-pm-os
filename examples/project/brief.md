# Project Brief: Custom Dashboards v2

**Status:** Active — pilot launching 2026-05-25
**DRI:** [PM name]
**Last updated:** 2026-05-18

## Problem

Today's dashboard builder is rigid: customers pick from 12 prebuilt templates or build from scratch in a clunky drag-and-drop editor. Account-level data shows only 22% of paid accounts have created ≥1 custom dashboard within 90 days — and accounts that do are 1.7x more likely to renew. Custom Dashboards v2 makes dashboard creation feel like editing a doc: AI-suggested layouts, drag-from-data-source widgets, instant sharing.

## Strategic Context

This is Goal 1 in the PM's GOALS.md and the top product priority for Q2. Marcus (VP Product) has called it "the single most important thing my team ships this quarter." NRR is the metric the board grades on, and dashboard creation is the single strongest leading indicator of NRR we've found.

## Current State (2026-05-18)

- **Design:** v2 mockups approved 2026-05-15. Diego has final empty-state designs pending PM copy review (due Monday).
- **Engineering:** Sprint planning Tuesday. Priya estimates 4 weeks to staging-ready, 6 weeks to GA.
- **Pilot:** Targeting 15 mid-market accounts, 60-day pilot starting 2026-05-25. CS-proposed cohort under PM review.
- **Activation flow:** First-time-user tour designed; needs final copy.

## Key Decisions (so far)

| Date | Decision | See |
|------|----------|-----|
| 2026-04-08 | Use AI-suggested layouts (not free-form only) for first-time users | `decision-log.md` |
| 2026-04-22 | Cut "shared workspaces" from v1 — too much scope; ships in v2.1 | `decision-log.md` |
| 2026-05-02 | Pilot cohort criteria: mid-market only, no active escalations, no in-flight expansion | `decision-log.md` |

## Open Questions

- Does the AI-suggested layout need a "explain why this layout" affordance for trust? (Customer interviews mixed)
- Can we ship without the shared workspaces feature and still get a meaningful pilot signal? (Hypothesis: yes — sharing isn't on the critical activation path)
- What's the kill criterion if pilot accounts don't engage by day 30?

## Related Files

- `prd.md` — full requirements
- `decision-log.md` — go/no-go and scope decisions
- `research/customer-interviews-2026-Q1.md` — 8 interviews that shaped v2 hypothesis
- `research/cohort-analysis.md` — the 1.7x retention finding
