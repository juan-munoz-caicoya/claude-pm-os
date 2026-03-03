# Workflow: PRD Creation

## Trigger
When `/prd-draft` is invoked, or when a new initiative needs formal requirements documentation.

## Inputs Needed
- Initiative name or problem area
- Any existing research, meeting notes, or context

## Process

### Step 1: Socratic Questioning
- Use `Templates/socratic-questioning.md` framework
- Ask 3-5 questions to draw out the problem, solution direction, and scope:
  1. What's the problem and how painful is it? (evidence, not opinions)
  2. Who experiences it most? (be specific — segment, geo, behavior)
  3. What's the smallest version we can ship to learn?
  4. How will we know if it worked? What's the kill switch?
  5. Why now? What changes if we wait 3 months?
- Don't proceed to drafting until the problem is crisp

### Step 2: Research Evidence
- Read relevant `Projects/` folder for existing research and context
- Read `Knowledge/Reference/` files for domain knowledge
- Read `Knowledge/Research/` for competitive and market context
- Search for customer quotes, data points, or past decisions that inform the PRD

### Step 3: Draft Iteratively
- Use `Templates/prd.md`
- **First pass:** TL;DR sections only (Problem, Why Now, Who, Desired Outcome, Proposed Approach)
- **Get alignment** on direction before filling Extended versions
- **Second pass:** Scope tables (use cases, non-goals), Success Metrics, Risks
- **Third pass:** Dependencies, Decision Log, Links

### Step 4: Review Through All 4 Lenses
- `reviewers/engineering.md` — Is this buildable? Effort? Dependencies? Would eng push back?
- `reviewers/commercial.md` — Will merchants use this? Value prop clear for sales pitch?
- `reviewers/finance.md` — Unit economics? Cost per transaction? Margin impact?
- `reviewers/executive.md` — Does the [CEO] care about this? Strategic alignment? Competitive urgency?

### Step 5: Finalize
- Resolve open questions surfaced by reviewers
- Ensure compliance dependencies are flagged (banking is regulated)
- Add kill criteria: what would make us stop this initiative?
- Log key scope decisions in the project's decision-log.md

## Output
- PRD saved to relevant `Projects/` folder
- Key decisions logged in project's `decision-log.md`

## Quality Checks
- [ ] Problem statement is specific, quantified, and evidence-backed
- [ ] TL;DR sections can stand alone — a busy reader gets the picture
- [ ] Scope is explicit: what's in v1, what's out, and why
- [ ] Success metrics have both targets and kill thresholds (or signals if early-stage)
- [ ] Compliance dependencies called out
- [ ] No vague language: "improve engagement" → specific metric with target
