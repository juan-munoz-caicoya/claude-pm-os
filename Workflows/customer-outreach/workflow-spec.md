# Workflow: Customer Outreach

## Trigger
When `/outreach-draft` is invoked, or when drafting customer-facing emails for pilots, feedback, or activation.

## Inputs Needed
- Who is the audience? (specific customer, segment, or cohort)
- What's the purpose? (activation, feedback, check-in, pilot invite)
- Any specific offer or ask

## Process

### Step 1: Define Audience and Context
- Clarify: Are we writing to a known customer or a segment?
- If known customer: read `Knowledge/People/[name].md` if available
- Read relevant `Projects/` folder for the initiative context
- Read `GOALS.md` for how this outreach connects to current goals

### Step 2: Draft Variants
- Use `Templates/customer-outreach-email.md`
- **Variant A (Activation/Invite):** Pain-first opening → value prop → pricing transparency → CTA
- **Variant B (Feedback/Check-in):** Context → specific ask → why it matters to them → low-friction CTA
- Keep each variant under 150 words

### Step 3: Review
- Apply `reviewers/commercial.md` lens — would a merchant respond to this? Is the value prop clear?
- Check: Is there a single, clear CTA? (not 3 options)
- Check: Is pricing stated plainly? (no "contact us for pricing")
- Tone check: warm but direct, PM reaching out, not marketing blast

### Step 4: Finalize
- Pick the best variant or combine elements
- Suggest subject line options (short, specific — what they get, not what you want)

## Output
- Email draft(s) ready to send
- Saved to relevant `Projects/` folder or `_temp/`

## Quality Checks
- [ ] Opens with their pain, not our product
- [ ] Specific mechanics: what they get, how it works, what it costs
- [ ] Single clear CTA
- [ ] Under 150 words
- [ ] No corporate jargon — reads like a person wrote it
