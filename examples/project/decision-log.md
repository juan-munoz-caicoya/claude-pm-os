# Decision Log: Custom Dashboards v2

Track key decisions, their context, and outcomes. Append new entries at the top (newest first).

---

| Date | Decision | Context | Alternatives Considered | Decided By | Source |
|------|----------|---------|------------------------|------------|--------|
| 2026-05-02 | Pilot cohort criteria: mid-market only, no active escalations, no in-flight expansion | Need clean signal from pilot — escalations and expansion deals would contaminate adoption metrics | (a) Mixed cohort with controls — rejected, too noisy; (b) Enterprise only — rejected, too small a sample | Marcus + PM + CS lead | Slack thread #cdv2-pilot 2026-05-02 |
| 2026-04-22 | Cut "shared workspaces" from v1; ships in v2.1 | Eng estimated 4 weeks for v1 scope, 9 weeks with workspaces — would miss Q2 activation window | (a) Ship workspaces, slip Q2 — rejected, blows activation goal; (b) Build workspaces-lite in v1 — rejected, no clear customer-validated lite version | PM with Marcus sign-off | PRD v3, Meetings/biweekly/2026-04-22 |
| 2026-04-08 | Use AI-suggested layouts for first-time users (vs. free-form only) | Customer interviews showed first-time builders abandon at the blank canvas. AI-suggestions reduce activation friction. | (a) Free-form only — rejected, replicates the v1 abandonment problem; (b) Templates-only fallback — rejected, doesn't differentiate from competitors | PM | research/customer-interviews-2026-Q1.md |

---

## How to Use This Log

**What gets logged:**
- Go/no-go decisions on initiatives or pilots
- Pricing approvals or changes
- Scope changes (what's in/out of v1)
- Strategic direction shifts
- Vendor selections or contract decisions
- Architecture or technical approach decisions

**Source column:** Link to meeting notes, PRD, Slack thread, or email where the decision was made.
