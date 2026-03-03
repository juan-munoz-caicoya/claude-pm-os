# Workflow: Pilot Review

## Trigger
When `/pilot-review` is invoked, or at 60-day and 90-day pilot checkpoints.

## Inputs Needed
- Which pilot to review
- Quantitative data (usage metrics, adoption rates, transaction volumes)
- Qualitative data (customer feedback, interview notes, support tickets)
- Duration so far (to determine 60-day vs 90-day framework)

## Process

### Step 1: Gather Data
- Read the pilot's `Projects/` folder for context and original success criteria
- Read `Knowledge/Reference/pilot-methodology.md` for the review framework
- Ask for: adoption rate, usage frequency, transaction volume, NPS, customer quotes
- Pull from Notion, dashboards, or ask Juan for current numbers

### Step 2: Apply Review Framework
- **If 60 days:** Use the 60-Day Review Framework from `pilot-methodology.md`
  - Adoption %, engagement depth, qualitative themes, operational load, technical stability
  - Decision: Continue / Adjust / Pause and investigate
- **If 90 days:** Use the full 90-Day Go/No-Go Framework
  - Quantitative: adoption, usage, volume, revenue, NPS
  - Qualitative: top 3 themes, customer quotes, internal sentiment
  - Unit economics: cost to serve, marginal cost at 10x, revenue per customer
  - Recommendation: Proceed to GA / Iterate / Kill

### Step 3: Draft Assessment
- Structure: What we set out to test → What we learned → Recommendation
- Lead with the recommendation — don't bury it
- Include at least 3 customer quotes that represent the range of sentiment
- Be honest about what didn't work — frame as learning, not failure

### Step 4: Review
- Apply `reviewers/executive.md` lens — is the recommendation defensible? Would the [CEO] agree?
- Apply `reviewers/commercial.md` lens — if proceeding, is the value prop clear enough for sales?
- Apply `reviewers/finance.md` lens — do the economics work at scale?

### Step 5: Log Decision
- Prompt to update the project's `decision-log.md` with the recommendation and outcome
- If killing: document what we learned and why — this is valuable data for future initiatives

## Output
- Pilot review document in relevant `Projects/` folder
- Decision logged in project's `decision-log.md`

## Quality Checks
- [ ] Original success criteria referenced — are we measuring what we said we'd measure?
- [ ] Data supports the recommendation (not just vibes)
- [ ] Customer quotes included (at least 3)
- [ ] Unit economics assessed (even rough estimates)
- [ ] Clear next steps with owners and timelines
- [ ] Kill criteria addressed: should we continue or stop?
