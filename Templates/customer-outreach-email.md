# Customer Outreach Email

---

## Variant A: Activation / Invite

**Subject:** [Short, specific — what they get, not what you want]

Hi [Name],

[Pain-first opening — 1-2 sentences about the problem they face. Be specific to their segment.]

[Value prop — what we're offering and how it helps. Clear mechanics: what they get, how it works, what it costs.]

[Pricing transparency — state it plainly. No hidden fees, no "contact us for pricing."]

[CTA — one clear next step. Link, reply, or calendar.]

[Sign-off]
[Your name]

---

## Variant B: Feedback / Check-in

**Subject:** [Casual, direct — "Quick question about [topic]"]

Hi [Name],

[Context — remind them of the relationship. 1 sentence.]

[The ask — specific question or feedback request. Make it easy to answer.]

[Why it matters to them — how their input shapes what we build for them.]

[Low-friction CTA — reply to this email, 15-min call, or quick survey.]

Thanks,
[Your name]

---

## Instructions for Claude

When running `/outreach-draft`:
1. Ask: Who is the audience? What's the offer or ask? What segment?
2. Read `Knowledge/People/[recipient].md` if writing to a specific person
3. Read `GOALS.md` and relevant `Projects/` folder for context
4. Draft both variants — Activation for new engagement, Feedback for existing relationship
5. Principles:
   - **Pain-first** — open with their problem, not our product
   - **Specific mechanics** — what they get, how it works, what it costs
   - **Transparent pricing** — always state pricing plainly
   - **One CTA** — don't give 3 options, give 1 clear next step
   - **Short** — under 150 words per variant
6. Tone: warm but direct. Not salesy, not corporate. Like a PM reaching out, not marketing.
7. If the user has set a default name (in `GOALS.md` or memory), substitute it for `[Your name]` automatically.
