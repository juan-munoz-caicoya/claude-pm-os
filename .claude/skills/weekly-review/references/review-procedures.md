# Weekly Review — Detailed Procedures

## Part 1: Scan the Week

1. **Read current state:**
   - Read `Tasks/active.md` and `Tasks/backlog.md`
   - Read `GOALS.md` for current priorities

2. **Scan what happened:**
   - Check `Projects/` folders for files modified this week
   - Check `Meetings/` for all meeting notes from this week
   - Check `_temp/` for any daily briefs or working documents created this week
   - Read `_temp/inbox.md` if it exists — these are raw captures from `/capture` that need routing
   - If Granola MCP is available, pull meeting transcripts from this week

### Slack scan for the week

1. **Read `Knowledge/Reference/slack-sources.md`** for the full list of DMs, group chats, and channels.
2. **Scan all sources using Slack MCP tools** (`slack_read_channel`, `slack_search_public_and_private`):
   - Read this week's messages from all listed channels
   - Read this week's DM conversations with all listed people
   - Search for group chats involving listed people
3. **Extract for the review:**
   - **Unlogged decisions:** Decisions made in Slack that aren't captured in meeting notes or decision logs
   - **Knowledge updates:** New customer info, vendor updates, competitive intel, domain knowledge from conversations
   - **Unresolved threads:** Questions or asks from the week that were never answered
   - **People updates:** Communication preferences, role changes, or priorities learned from Slack interactions
   - **Action items:** Tasks assigned in Slack that may not be in Tasks/active.md
4. Feed these findings into Part 2 proposals — they should appear in the relevant OS update sections (Knowledge/, Tasks/, decision log, etc.)

## Part 2: Propose OS Updates

### Tasks/ update
- Identify completed items in `active.md` → propose moving to `Tasks/archive/[week].md`
- Identify items that slipped (still open, no progress) → flag them
- Check `backlog.md` for items that should promote to active next week
- Propose the updated `active.md` for next week
- Show diff: what moved to archive, what's new, what slipped

### Knowledge/ updates
- If meetings or project work revealed new domain knowledge → propose edits to `Knowledge/Reference/domain-knowledge.md` or `glossary.md` (or whichever Reference files apply)
- If competitor information surfaced → propose update to `Knowledge/Research/competitors.md`
- If stakeholder preferences or positions were learned → propose updates to relevant `Knowledge/People/` files
- For each proposed update, show: which file, what to add/change, why

### Knowledge/Reference/ freshness check
- Read the `Last updated:` timestamp on the first line of every file in `Knowledge/Reference/`
- Flag any file where the timestamp is older than 14 days:
  - "[file]: last updated [date] — [N] days ago. Review and update or confirm still current."
- If a file has no timestamp, flag it: "[file]: missing Last updated timestamp — add one."
- Convention: every Reference file starts with `Last updated: YYYY-MM-DD` on line 1.

### GOALS.md flag
- If any decisions this week shifted priorities, added constraints, or changed strategic direction, flag it:
- "This week's [meeting/decision] may affect GOALS.md — [specific reason]. Review and update if priorities shifted."
- Never auto-edit GOALS.md.

### Skill/template/CLAUDE.md improvements
- If any skill was used this week and felt wrong, incomplete, or clunky, propose a specific edit
- If a template didn't fit the actual output needed, propose a change
- If CLAUDE.md references are outdated or a new pattern emerged, propose the edit
- Show the diff for each proposed change — don't auto-apply

### Process inbox (`_temp/inbox.md`)
- Read every item captured via `/capture` this week
- For each item, propose one of:
  - **Route to Tasks/** — it's a to-do → propose adding to `active.md` or `backlog.md`
  - **Route to Projects/** — it belongs to a specific initiative → propose where
  - **Route to Knowledge/** — it's a fact, insight, or stakeholder note → propose which file
  - **Kill it** — it's stale, duplicate, or no longer relevant → propose deleting with reason
- Show the full routing proposal. After approval, clear `_temp/inbox.md` (reset to just the `# Inbox` header)

### Decision log scan
- Review meeting notes and project changes for decisions made this week
- Check if those decisions are already logged in the relevant `Projects/[name]/decision-log.md`
- For any unlogged decisions, propose entries with: date, decision, context, source

### Nudge hygiene (`_temp/nudges.md`)
- Read all nudges from this week
- For each nudge:
  - **Resolved:** Response received, deliverable delivered → mark as resolved, propose archiving
  - **Overdue:** No response past expected date → flag for follow-up next week
  - **Pattern:** If the same person appears 3+ times in nudges over the past 2 weeks, flag it: "[Person] has needed [N] nudges in 2 weeks. Pattern issue — consider addressing in 1:1 or escalating."
- Propose the cleaned `_temp/nudges.md` (resolved items removed, overdue items carried forward)

## Part 3: OS Update Summary Format

Present as:

**Completed this week:**
- [Items moving to archive]

**Slipped / carried forward:**
- [Items that didn't progress — flag why if known]

**Promoting to active next week:**
- [Items moving from backlog]

**Knowledge updates proposed:**
- [File]: [What to update] — [Why]

**Stale Reference files (14+ days):**
- [File]: last updated [date] — [action needed]

**GOALS.md flag:**
- [Flag if relevant, or "No changes detected"]

**OS improvements proposed:**
- [Skill/template/CLAUDE.md]: [Proposed edit] — [Why]

**Inbox routing (`_temp/inbox.md`):**
- [Item] → [Route to X / Kill — reason]

**Nudge status:**
- Resolved: [N] nudges closed
- Overdue: [N] — [list who + what]
- Patterns: [flag if any person has 3+ nudges in 2 weeks]

**Decisions to log:**
- [Project]: [Decision] — [Source]

Wait for approval before applying any changes.

## Part 4: Weekly Team Update

After review is approved, draft the Friday team summary:
- Use `Templates/weekly-update.md`
- **What's going well** — pull from completed items and progress this week
- **Risks or blockers** — pull from slipped items and open blockers
- **Next week's focus** — pull from the updated `active.md`
- **Support needed or decisions** — pull from open asks and upcoming decision points

Output:
- Slack-ready: no document headers, no metadata, just the update
- Paste-ready for the wider team channel
- Tone: direct, momentum-forward, accessible (not just for leadership)
