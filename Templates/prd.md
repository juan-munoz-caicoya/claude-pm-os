# PRD: [Initiative Name]

**DRI**: [Name] | **Status**: Draft / In Review / Approved | **Last updated**: YYYY-MM-DD

---

## Problem

> [2-3 sentence TL;DR. Lead with the customer pain. Quantify if possible (% of users affected, support tickets, revenue at risk).]

<details>
<summary><strong>Extended version</strong></summary>

<!-- Expand on the problem with supporting evidence:
- What's happening today (current state)
- Why it's painful (friction, cost, lost opportunity)
- Data or signals backing it up -->

</details>

## Why Now

> [1-2 sentences. Link to strategic priority, OKR, or external trigger.]

<details>
<summary><strong>Extended version</strong></summary>

<!-- Why this over other things?
- Strategic alignment (company priorities, OKRs)
- External triggers (competitor moves, regulatory deadlines, customer churn signals)
- What changes if we wait -->

</details>

## Who

> [One precise sentence. Be specific: name segment, geo, size, and behavior — not "our customers."]

<details>
<summary><strong>Extended version</strong></summary>

<!-- Break down the audience:
- Primary user (who benefits most)
- Secondary users (who else is affected)
- Segments, geos, or criteria that define the audience -->

</details>

## Desired Outcome

> [One customer outcome and one business outcome. No feature descriptions here.]

## Proposed Approach

> [2-3 sentences. High-level solution direction — frames the conversation, doesn't spec it.]

<details>
<summary><strong>Extended version</strong></summary>

<!-- Describe the approach in more detail:
- Key design decisions or principles
- Vendor / partner dependencies
- How the solution works at a high level
- What makes this the right starting point -->

</details>

## Scope

### In (v1) — Use Case 1: [Name]

| Step | Description |
|------|-------------|
| | |

### In (v1) — Use Case 2: [Name]

<!-- Add more use case tables as needed. Remove if only one use case. -->

| Step | Description |
|------|-------------|
| | |

### Out (non-goals / follow-up)

| Item | Why out |
|------|---------|
| | |

## Success Metrics

<!-- Use bullets for early-stage initiatives. Switch to table with Target / Kill Threshold once baselines are established. -->

- **[Metric 1]** — [What it tells us]
- **[Metric 2]** — [What it tells us]
- **[Metric 3]** — [What it tells us]

## Key Risks & Open Questions

| Risk Area | Risk / Question | Owner | Status | Scope |
|-----------|-----------------|-------|--------|-------|
| | | | Open / In progress / Resolved | v1 / Post-v1 |

## Dependencies

**v1**: [None / list any blockers]

**Post-v1**: [Teams, vendors, compliance sign-offs, technical prerequisites]

## Decision Log

<!-- Append entries as decisions are made. Link to meeting notes or source documents. -->

| Date | Decision | Detail | Source |
|------|----------|--------|--------|
| | | | |

---

**Links**: [Research]() · [Design]() · [Eng Spec]()

---

## Instructions for Claude

When running `/prd-draft`:
1. Start with Socratic questioning (reference `Templates/socratic-questioning.md`):
   - What's the problem and how painful is it?
   - Who experiences it most?
   - What's the smallest version we can ship to learn?
   - How will we know if it worked?
2. Read relevant `Projects/` folder and `Knowledge/Reference/` files for context
3. Draft iteratively — TL;DR sections first, Extended versions after alignment
4. Run through all 4 reviewer lenses before finalizing:
   - `reviewers/engineering.md` — Is this buildable? What's missing technically?
   - `reviewers/commercial.md` — Will customers use this? Is the value prop clear?
   - `reviewers/finance.md` — What are the unit economics?
   - `reviewers/executive.md` — Does this serve the current strategic priority?
5. Flag compliance / regulatory / privacy dependencies explicitly if relevant to your domain
6. After finalizing, prompt to log key decisions in the project's `decision-log.md`
