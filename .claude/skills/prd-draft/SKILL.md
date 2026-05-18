---
name: prd-draft
description: Socratic PRD scaffolding with iterative drafting through problem definition to final spec. Use when user says "write a PRD", "draft requirements", "new feature spec", or "product requirements".
---

# /prd-draft — PRD Creation

## What This Does
Guide through problem definition using Socratic questioning, then draft a PRD iteratively.

## Process

1. **Socratic questioning phase:**
   - Read `Templates/socratic-questioning.md` for the framework
   - Ask 3-5 questions to sharpen the problem:
     1. What's the problem and how painful is it? (evidence, not opinions)
     2. Who experiences it most? (specific segment)
     3. What's the smallest version we can ship to learn?
     4. How will we know if it worked? What's the kill switch?
     5. Why now?
   - Don't proceed until the problem statement is crisp

2. **Research:**
   - Read relevant `Projects/` folder and `Knowledge/Reference/` files
   - Read `Knowledge/Research/` for competitive context
   - Pull customer quotes, data points, or past decisions

3. **Draft iteratively using `Templates/prd.md`:**
   - **First pass:** TL;DR sections only (Problem, Why Now, Who, Desired Outcome, Proposed Approach)
   - Get alignment before continuing
   - **Second pass:** Scope tables, Success Metrics, Risks
   - **Third pass:** Dependencies, Decision Log, Links

4. **Review through all 4 lenses:**
   - Read and apply `reviewers/engineering.md`, `reviewers/commercial.md`, `reviewers/finance.md`, `reviewers/executive.md`
   - Surface concerns from each perspective

5. **Finalize:**
   - Resolve open questions surfaced by reviewers
   - Flag compliance / regulatory / privacy dependencies if relevant
   - Add kill criteria: what would make us stop this initiative?
   - Prompt to log key scope decisions in the project's `decision-log.md`

6. **Output:**
   - Save PRD to relevant `Projects/` folder
   - Key decisions logged in project's `decision-log.md`

## Quality Checks
- [ ] Problem statement is specific, quantified, and evidence-backed
- [ ] TL;DR sections can stand alone — a busy reader gets the picture
- [ ] Scope is explicit: what's in v1, what's out, and why
- [ ] Success metrics have both targets and kill thresholds (or signals if early-stage)
- [ ] Compliance / regulatory dependencies called out (if applicable)
- [ ] No vague language: "improve engagement" → specific metric with target
