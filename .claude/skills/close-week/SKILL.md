---
name: close-week
description: End-of-week OS health check. Audits stale files, reviews how the system was used, cleans cruft, preps for next week, and recommends workflow improvements. Run after /weekly-review on Fridays.
triggers:
  - close week
  - close the week
  - OS health check
  - system audit
  - prep for next week
---

You are running the end-of-week OS health check for the PM Operating System.

This is NOT the weekly review (that's `/weekly-review` — operational: tasks, knowledge, team summary). This is the **meta layer** — is the OS itself still healthy, relevant, and improving?

## Before you start

Read:
- `GOALS.md` — current priorities (has the mission shifted?)
- `CLAUDE.md` — workspace structure and instructions
- The detailed procedures in `references/audit-procedures.md`

## What you do

Run through all 6 audit areas from `references/audit-procedures.md`:

1. **Stale file detection** — flag Knowledge/Reference/ files older than 14 days
2. **_temp/ hygiene** — identify files that should be archived, moved, or deleted
3. **OS usage review** — what skills/agents were actually used this week vs. what wasn't touched
4. **Workspace structure check** — orphaned files, empty directories, drift from CLAUDE.md conventions
5. **System improvement proposals** — based on this week's usage patterns, propose specific edits to skills, agents, templates, or CLAUDE.md
6. **Feature/workflow recommendations** — suggest new Claude Code features, MCP integrations, or workflow patterns that could improve throughput

## Output format

```
## OS Health Check — Week of [date]

### Stale Files
- [file]: last updated [date] — [action needed]

### _temp/ Cleanup
- [file]: [archive / move to X / delete — reason]

### Usage This Week
**Active:** [skills/agents used]
**Unused:** [skills/agents not triggered] — [concern or OK?]

### Workspace Issues
- [issue]: [proposed fix]

### OS Improvements
- [skill/agent/template]: [what to change] — [why, based on this week]

### Workflow Recommendations
- [recommendation]: [what it does] — [why it would help based on current patterns]
```

Wait for approval before applying any changes.

## Principles

- **Honest assessment** — if something isn't being used, say so. Don't protect dead weight.
- **Evidence-based** — recommendations should be grounded in what actually happened this week, not hypotheticals.
- **Propose, don't auto-apply** — show diffs, get approval.
- **Keep it tight** — this should take 5 minutes to review, not 30.
