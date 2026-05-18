---
name: status-update
description: Drafts biweekly leadership updates for projects using the standard template. Use when user says "status update", "biweekly update", "leadership update", or "prep the bi-weekly".
---

# /status-update — Biweekly Leadership Update

## What This Does
Draft a bi-weekly update for the leadership meeting.

## Process

1. **Ask which project** to update (if not specified)

2. **Gather context:**
   - Read the relevant `Projects/` folder for recent changes and deliverables
   - Read the most recent update in `Meetings/biweekly/` for previous metrics and status
   - Read `GOALS.md` for current strategic priorities
   - Pull metrics from the previous update's scorecard; ask for updated numbers if not in files; compute deltas

3. **Draft using template:**
   - Use `Templates/biweekly-update.md`
   - Fill in all sections: Goal, Phase table, Scorecard, Progress, Outcomes, Next Sprint, Risks/Decisions/Asks
   - Sort Risks/Decisions/Asks by urgency: 🔴 → 🟡 → ⚪
   - Keep updates output-focused (what shipped/moved, not what was worked on)

4. **Review through executive lens:**
   - Apply `reviewers/executive.md` perspective
   - High-agency framing: "what we learned" not "what failed"
   - Decision asks have recommendations, not open-ended questions
   - Phone-readable: tight bullets, clear headers

5. **Output:**
   - Save to `Meetings/biweekly/[date]-[project]-update.md`
   - Slack-ready version for pre-read sharing
   - Remind to share the pre-read in Slack and send the link separately to any leaders who might miss the channel post
   - After the meeting: add a "Decision / Outcome" column to the Risks/Decisions/Asks table

## Quality Checks
- [ ] Every initiative has a status color and one-line update
- [ ] Scorecard shows deltas from previous period
- [ ] Risks/Decisions/Asks sorted by urgency
- [ ] No walls of text — every section is scannable
- [ ] Decision asks have clear recommendations, not open-ended questions
