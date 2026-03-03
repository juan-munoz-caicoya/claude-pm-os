# Meeting Notes

---

## Output 1: Notion Archive (full record)

**Meeting:** [Name / type]
**Date:** YYYY-MM-DD
**Attendees:** [Names]

### Key Decisions
- [Decision made — specific, actionable]
-

### Discussion Summary
- **[Topic 1]:** [What was discussed, key points, context]
- **[Topic 2]:** [What was discussed, key points, context]

### Action Items

| Action | Owner | Due |
| --- | --- | --- |
| | | |

### Open Questions
- [Question that needs follow-up — who should answer]
-

### Follow-ups Needed
- [What needs to happen next, and when]
-

---

## Output 2: Slack Summary (share-ready)

<!-- No tables in Slack — use bullets only. No header metadata.
     Paste this directly into a Slack message. -->

**[Meeting name] — [Date]**

**Decisions:**
- [Decision 1]
- [Decision 2]

**Action items:**
- [Owner]: [Action] (by [date])
- [Owner]: [Action] (by [date])

**Key takeaways:**
- [Most important thing to know if you weren't there]
- [Second most important]

---

## Instructions for Claude

When running `/meeting-notes`:
1. Accept raw notes (voice transcript, bullet points, or paste)
2. Do NOT assume an agenda — extract structure from the content
3. Produce BOTH outputs: Notion archive (full) and Slack summary (concise, no tables)
4. For the Slack output: no document headers, no tables — pure bullets, ready to paste
5. Route the Notion archive to the appropriate `Meetings/` subfolder (biweekly/, 1on1s/, standups/)
6. **People/ auto-update trigger:** After processing, check attendees against files in `Knowledge/People/`. If new context was learned about someone's preferences, priorities, positions, or communication style, propose an update to their file. Example: "I noticed [person] pushed back on [topic] — want me to update their People/ file?"
7. Identify decisions that should be logged — prompt to update `[project]/decision-log.md` if a go/no-go, pricing approval, scope change, or strategic direction shift was made
