---
name: today
description: Morning kickstart that verifies priorities, surfaces overdue items, and generates a daily action brief. Use when user says "morning brief", "start my day", "what should I focus on today", or "daily priorities".
---

# /today — Daily Kickstart

Morning forcing function. Not a status report — a kick to act. You read this and immediately know what to do first, have no excuse to be stuck, and feel urgency to move.

## Process

### Step 0: Goals check (ALWAYS FIRST — non-negotiable)

- Read `GOALS.md` before anything else.
- The daily brief is a **goal-pursuit plan**, not a task list. Every priority must map to a goal.
- **Stack priorities by goal impact, not urgency.** Top-priority goal actions come before lower-priority goal actions unless a lower-priority item is a 10-minute fix.
- If the top-priority goal has overdue items while the PM is spending time on lower-priority goals, call it out explicitly: "You're working on Goal [N] while Goal 1 has [X] overdue."
- If the PM has set a Daily Reminder in memory (e.g., a recurring habit or focus), surface it.

### Step 1: Read and verify current state

- Check `_temp/eod-[previous day].md` for carry-forwards and tomorrow prep notes
- Read `Tasks/active.md`, recent `Meetings/` notes (last 5 days), recent `Projects/` changes (last 2 days)
- **Scan Slack (last 12 hours):** Read `Knowledge/Reference/slack-sources.md` for the full list. Scan all DMs, group chats, and channels listed there. Use Slack MCP tools (`slack_read_channel`, `slack_search_public_and_private`) to pull recent messages. Surface: decisions made, questions asked of the PM, blockers raised, anything needing a response.
- **Before generating the brief:** show active priorities from `Tasks/active.md` and ask "Still accurate?" — update if needed, then proceed

### Step 2: Generate the brief

See `references/brief-format.md` for the detailed format of each section.

Six sections, in order:
1. **Goal Scorecard** — For each goal in GOALS.md: RED/YELLOW/GREEN + one-line status. This forces the PM to see the full picture before diving into tasks.
2. **Today's Priorities (top 3)** — what, next action, blockers with options to unblock. **Each priority must show which goal it serves.** Top-priority goal actions listed first.
3. **Overdue Action Items** — unresolved items from last 7 days of meeting notes
4. **Overdue Nudges** — from `_temp/nudges.md`, flag patterns
5. **Deadlines This Week** — anything with approaching due dates
6. **The One Thing** — highest-leverage single item for the top-priority goal. Be opinionated. Be uncomfortable if needed.

### Step 3: Friday nudge

If today is Friday, add at top: "It's Friday — run `/weekly-review` this afternoon." Don't run the review here.

### Step 4: Output

- Display inline — no preamble, straight into the brief
- Save to `_temp/today-[date].md`

## Critical Rules

- Never assume `active.md` is truth — always verify first
- Every item has a next action, not just a status
- Never state a blocker without proposing a way through it
- "Make progress on" is banned — say what specifically to do
- If something has been sitting for days, call it out

## Tone

Direct. High-agency. Action-oriented. See `references/brief-format.md` for detailed tone principles.

The test: the PM reads this and within 30 seconds knows exactly what to do first.
