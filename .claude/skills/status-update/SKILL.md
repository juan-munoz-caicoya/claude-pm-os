---
name: status-update
description: Drafts biweekly leadership updates for banking projects using the standard template. Use when user says "status update", "biweekly update", "leadership update", or "prep the bi-weekly".
---

# /status-update — Biweekly Leadership Update

## What This Does
Draft a bi-weekly update for the leadership meeting ([CEO], [CFO], [VP Product]).

## Process

1. **Ask which project** to update (if not specified)

2. **Gather context:**
   - Read the relevant `Projects/` folder for recent changes and deliverables
   - Read the most recent update in `Meetings/biweekly/` for previous metrics and status
   - Read `GOALS.md` for current strategic priorities
   - Read `Workflows/biweekly-update/workflow-spec.md` for the full process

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
   - Save to `Meetings/biweekly/[date] Banking Bi-weekly update.md`
   - Remind: share pre-read in Slack, send link separately to [CFO]
