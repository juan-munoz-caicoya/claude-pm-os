---
name: eod
description: End-of-day shutdown routine that processes meetings, updates tasks, cleans inbox, and preps tomorrow. Use when user says "end of day", "wrap up", "daily shutdown", or "process today's meetings".
---

# /eod — End of Day Processing

Daily shutdown routine. 5-10 minutes. Capture everything from the day so nothing leaks overnight and tomorrow's `/today` starts clean.

This is cleanup, not reflection. Get in, process everything, get out.

## Process (7 steps)

Run each step in order. See `references/step-details.md` for full procedures.

1. **Process ALL meetings from today (GATE — don't skip)** — Meetings are the richest context source. Check Granola for every meeting that happened today. If Granola MCP is not connected, explicitly ask the PM to open Granola and share/paste notes from each meeting before proceeding. **Do not move to Step 2 until all meetings are accounted for.** Run `/meeting-notes` for each. Show one at a time for approval.
2. **Scan Slack for today's context** — Read `Knowledge/Reference/slack-sources.md` for the full list. Scan all DMs, group chats, and channels using Slack MCP tools. Surface: decisions made, action items assigned to the PM, unresolved threads, anything needing a response. Show a summary before proceeding.
3. **Review today's Claude session activity** — Scan the current conversation for work done together during the day: messages drafted and sent, documents created or updated, strategic decisions made, analysis performed, Notion pages edited. This captures work that doesn't show up in meetings or Slack. Summarize what was accomplished.
4. **Update Tasks/active.md** — Walk through today's priorities: done, moved forward, didn't move, new items. Incorporate findings from meetings, Slack, AND session activity. Show diff, wait for confirmation.
5. **Process inbox** — Route `_temp/inbox.md` items to Tasks/, Projects/, Knowledge/, or kill. Skip if empty.
6. **Update nudge tracking** — Check `_temp/nudges.md` for resolved/overdue nudges. Cross-check Slack for responses. Show updates, apply after confirmation.
7. **Knowledge updates** — Propose edits to Knowledge/ files based on today's meetings, Slack conversations, and work. Show diffs. Skip if nothing new.
8. **Tomorrow preview** — Pull tomorrow's calendar (if MCP available) or check active.md. Flag prep needed.
9. **EOD summary** — Generate summary, save to `_temp/eod-[date].md`.

## Critical Rules

- Show each meeting for approval before saving — don't batch
- Show proposed `active.md` as a diff — don't auto-edit
- Show diffs for Knowledge/ updates — don't auto-edit
- Never edit GOALS.md directly

## Output

Save EOD summary to `_temp/eod-[date].md`. See `references/step-details.md` for the summary template.

## Connection to Other Skills

- `/today` reads `_temp/eod-[previous day].md` for carry-forwards
- `/weekly-review` references the week's eod files
- `/nudge` tracking is updated here daily
- `/meeting-notes` is invoked inline for unprocessed meetings
