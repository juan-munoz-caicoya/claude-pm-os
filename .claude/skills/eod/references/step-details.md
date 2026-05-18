# EOD — Detailed Step Procedures

## Step 1: Process ALL meetings from today (GATE)

**This is the most important step.** Meetings contain decisions, action items, and context shifts that feed every other step (task updates, nudges, knowledge). Skipping meetings means the rest of the EOD is working with incomplete information.

1. **Get the full list of today's meetings:**
   - **If Granola MCP is connected:** Use `mcp__granola__list_meetings` or `mcp__granola__get_meetings` to pull ALL meetings from today. List them for the PM to confirm.
   - **If Granola MCP is NOT connected:** Ask the PM explicitly: *"I don't have Granola connected. Can you open Granola and share/paste notes from today's meetings? I need all of them to process EOD accurately — meetings drive task updates, nudges, and knowledge."*
   - **Do not proceed to Step 2 until the PM confirms all meetings are accounted for**, or explicitly says there are none/no more.
   - Cross-reference against `Meetings/` folders — has this meeting already been processed via `/meeting-notes`?

2. **For each unprocessed meeting, run the full `/meeting-notes` process:**
   - Generate Slack summary (concise, paste-ready)
   - Generate archive version (full structured notes)
   - Route to correct `Meetings/` subfolder (1on1s/, standups/, biweekly/, or create new as needed)
   - Propose `Knowledge/People/` updates if communication preferences or positions were learned
   - Propose decision log entries for any decisions made
   - Flag `GOALS.md` changes if strategic direction shifted

3. **Show each meeting for approval before saving.** Don't batch — process one at a time so the PM can review.

4. **After all meetings are processed**, briefly summarize what was captured (decisions, action items, context shifts) before moving to Step 2. This summary becomes the foundation for task updates and nudges.

## Step 2: Scan Slack for today's context

1. **Read `Knowledge/Reference/slack-sources.md`** for the full list of DMs, group chats, and channels.
2. **Scan all sources using Slack MCP tools** (`slack_read_channel`, `slack_read_thread`, `slack_search_public_and_private`):
   - Read today's messages from all listed channels
   - Read today's DM conversations with all listed people
   - Search for group chats involving listed people
3. **Surface and summarize:**
   - **Decisions made:** Any decisions in channels or DMs that affect the PM's product area
   - **Action items for the PM:** Things assigned to or requested of the PM
   - **Unresolved threads:** Conversations where the PM was tagged or asked a question but hasn't responded
   - **Context for Knowledge/:** New information about customers, vendors, competitors, or domain knowledge
   - **Nudge responses:** Check if anyone responded to outstanding nudges
4. **Show the summary before proceeding** — the PM reviews what Slack surfaced, then move to task updates.

## Step 3: Review today's Claude session activity

Scan the current conversation for work done together during the day. This captures context that doesn't appear in meetings or Slack:

1. **Messages drafted and sent** — Slack messages to team members, stakeholders
2. **Documents created or updated** — Notion pages, PRDs, proposals, meeting notes
3. **Strategic analysis** — trade-off analysis, scope decisions, priority shifts discussed in session
4. **Files updated** — Tasks/active.md, Knowledge/ files, nudges, any other OS files modified
5. **Decisions made** — anything the PM decided or confirmed during the session

Summarize briefly: "During today's session, we [did X, Y, Z]." This ensures nothing gets lost between what happened in meetings, what happened in Slack, and what happened in Claude.

## Step 4: Update Tasks/active.md

Read today's `/today` brief from `_temp/today-[date].md` (or from active.md priorities if no brief exists).

Walk through each of today's priorities:

1. **What got done?** → Mark complete with a note
2. **What moved forward but isn't done?** → Update status and the specific next action
3. **What didn't move?** → Ask why. Carry forward with a note: "[Date]: didn't move because [reason]"
4. **Anything new come up today?** → Add it to the right priority level or in-flight workstreams

**Show the proposed updated `active.md` as a diff. Don't auto-edit — wait for the PM's confirmation.**

## Step 5: Process inbox

1. Read `_temp/inbox.md` for any `/capture` items from today
2. For each item, propose one of:
   - **Route to Tasks/** → it's a to-do (specify: active.md or backlog.md)
   - **Route to Projects/** → it belongs to a specific initiative (specify which folder)
   - **Route to Knowledge/** → it's a fact, insight, or stakeholder note (specify which file)
   - **Kill it** → stale, duplicate, or no longer relevant (state why)
3. After approval, remove routed items from inbox
4. If inbox is empty, skip this step — say "Inbox clean."

## Step 6: Update nudge tracking

1. Read `_temp/nudges.md`
2. For each open nudge:
   - **Did they respond today?** → Mark as resolved, note the outcome
   - **Is it now overdue?** → Flag it: "[Person] — [topic] — expected by [date], now [N] days overdue"
3. Show proposed updates. Apply after confirmation.

## Step 7: Knowledge updates

Based on today's meetings, conversations, and work:

1. Propose updates to any `Knowledge/` files where something new was learned:
   - `Knowledge/Research/customer-evidence.md` (or equivalent) — new customer quotes, objections, signals
   - `Knowledge/Reference/domain-knowledge.md` — new domain knowledge
   - `Knowledge/Research/competitors.md` — competitive intel
   - `Knowledge/People/` — communication preferences, positions, priorities learned today
2. **Show diffs for each proposed update. Don't auto-edit.**
3. If nothing new was learned today, skip — say "No knowledge updates."

## Step 8: Tomorrow preview

1. If Google Calendar MCP is connected: pull tomorrow's calendar and flag anything needing prep
   - Format: **"[Time] — [Meeting] — Prep: [specific action]"**
   - Examples:
     - "10am — 1:1 with [manager] — Read their People/ file. Have the current scoreboard ready."
     - "2pm — Pricing review with [finance lead] — Make sure the pricing memo is finalized."
2. If no calendar MCP: check `Tasks/active.md` daily focus table for tomorrow's planned focus and flag prep needed
3. If nothing needs prep, say "No prep needed for tomorrow."

## Step 9: EOD summary

Generate and display:

```
EOD Summary — [Date]

Meetings processed: X
Tasks completed: X
Tasks carried forward: X (list briefly)
Knowledge updates proposed: X
Nudges resolved: X / overdue: X
Inbox items routed: X
Tomorrow: [key prep items or "Clean start"]
```

Save to `_temp/eod-[date].md`.
