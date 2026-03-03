---
name: meeting-notes
description: Processes raw meeting notes into structured Notion archive and Slack summary with action items. Use when user says "process notes", "meeting notes", "summarize the meeting", or pastes raw transcript.
---

# /meeting-notes — Meeting Notes Processor

## What This Does
Process raw meeting notes (voice transcript, bullet points, or paste) into two outputs: a Notion archive and a Slack summary.

## Process

1. **Accept raw input:**
   - Voice transcript, bullet points, or pasted notes
   - Do NOT assume an agenda — extract structure from the content

2. **Read template:**
   - Use `Templates/meeting-notes.md` for the two-output format

3. **Produce Output 1: Notion Archive (full record)**
   - Meeting name, date, attendees
   - Key Decisions (specific, actionable)
   - Discussion Summary (by topic)
   - Action Items (table: action, owner, due date)
   - Open Questions
   - Follow-ups Needed

4. **Produce Output 2: Slack Summary (share-ready)**
   - No tables — bullets only
   - No document headers or metadata
   - Decisions, action items (owner + deadline), key takeaways
   - Ready to paste directly into Slack

5. **Route the Notion archive:**
   - Biweekly leadership meeting → `Meetings/biweekly/`
   - 1:1 → `Meetings/1on1s/`
   - Standup → `Meetings/standups/`
   - Other → ask where to save

6. **People/ auto-update trigger:**
   - After processing, check attendees against files in `Knowledge/People/`
   - If new context was learned about someone's preferences, priorities, positions, or communication style, propose an update
   - Example: "I noticed [person] pushed back on [topic] — want me to update their People/ file?"

7. **Decision log trigger:**
   - If a go/no-go decision, pricing approval, scope change, or strategic direction shift was detected, prompt: "Want me to log this decision in [project]/decision-log.md?"

8. **GOALS.md flag (prompt only — never auto-edit):**
   - If a strategic shift is detected (e.g., PMF mandate change, priority reorder, new constraint from leadership), flag it:
   - "This may affect GOALS.md — review and update if priorities shifted."
   - Never edit GOALS.md directly. The PM reviews and updates manually.
