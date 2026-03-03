---
name: weekly-review
description: Friday review that updates the PM OS and drafts a weekly team summary. Use when user says "weekly review", "friday review", "weekly update", or "team summary".
---

# /weekly-review — Friday Review & Weekly Update

End-of-week review that updates the PM OS and produces a Slack-ready team summary. Run once on Friday afternoon.

**Two outputs:**
1. **OS Update Summary** — proposed changes to Tasks/, Knowledge/, GOALS.md, skills/templates, decision logs
2. **Weekly Team Update** — Slack-ready message using `Templates/weekly-update.md`

**All updates are proposed, not auto-applied.** You review and approve each change.

## Process (4 parts)

See `references/review-procedures.md` for detailed procedures for each part.

### Part 1: Scan the Week
- Read `Tasks/active.md`, `Tasks/backlog.md`, `GOALS.md`
- Scan `Projects/`, `Meetings/`, `_temp/` for changes this week
- Read `_temp/inbox.md` for unprocessed captures
- Pull Granola meeting transcripts if MCP available
- **Scan Slack for the week:** Read `Knowledge/Reference/slack-sources.md` for the full list. Scan all DMs, group chats, and channels using Slack MCP tools. Surface: decisions made, unlogged action items, Knowledge/ updates, unresolved threads, and context that should feed into the review.

### Part 2: Propose OS Updates (7 areas)
1. **Tasks/** — archive completed, flag slipped, promote from backlog
2. **Knowledge/** — domain knowledge, competitors, People/ profiles
3. **GOALS.md** — flag if priorities shifted (never auto-edit)
4. **Skills/templates/CLAUDE.md** — propose improvements based on usage
5. **Inbox** — route all `/capture` items or kill with reason
6. **Decision log** — find unlogged decisions from meetings
7. **Nudge hygiene** — resolve, flag overdue, spot patterns (3+ nudges = flag)

### Part 3: Present OS Update Summary
Show structured summary of all proposed changes. Wait for approval before applying.

### Part 4: Draft Weekly Team Update
After review approved, draft using `Templates/weekly-update.md`:
- What's going well, risks/blockers, next week's focus, support needed
- Slack-ready, paste-ready, direct and momentum-forward

## Critical Rules

- Never auto-edit GOALS.md
- Show diffs for every proposed change
- Wait for approval before applying any changes
- Process inbox items: route or kill with reason, then clear inbox

## Tone

Structured and thorough for the OS review. Direct and concise for the team update. Flag problems plainly.
