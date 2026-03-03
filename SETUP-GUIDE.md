# PM Operating System — Setup Guide

## Quick Start

1. Clone this repo into your working directory
2. Open Claude Code from the cloned directory — it reads `CLAUDE.md` automatically
3. Fill in `GOALS.md` with your current role, goals, and constraints
4. Start using slash commands

## What to Customize First

1. **GOALS.md** — Your north star. Every skill references it. Fill this in before anything else.
2. **CLAUDE.md** — Update the header with your company and product area. Update the "When to Read What" table as you add context files.
3. **Knowledge/People/** — Add stakeholder profiles as you learn preferences. `/meeting-notes` and `/today` will prompt you to keep these fresh.
4. **Tasks/active.md** — Create and update weekly with current priorities. `/today` and `/standup` read this daily.

## First Skills to Try

| Command | Try it for |
|---------|-----------|
| `/today` | Every morning: verifies your priorities, then kicks you into action with concrete next steps |
| `/capture [thought]` | Anytime: instant capture to inbox — fastest path from idea to OS |
| `/think [topic]` | When you're stuck on a decision — structured thinking partner, not an output |
| `/weekly-review` | Friday afternoon: updates the whole OS, processes inbox, drafts team summary |
| `/status-update` | Before a bi-weekly: draft the leadership update |
| `/meeting-notes` | After any meeting: paste raw notes, get structured outputs |
| `/standup` | Daily: quick did/doing/blockers |
| `/slack-message` | Drafting a message to a specific person — reads their People/ file for tone |

## How to Add New Projects

1. Create folder: `Projects/[project-name]/`
2. Add a `brief.md` with: Problem, Strategic Context, Current Pricing (if relevant), Key Decisions, Related Files
3. Optionally add a `decision-log.md` (copy from `Templates/decision-log.md`)
4. The project will automatically be picked up by `/today`, `/status-update`, and other skills

## How to Evolve the OS

| What | When | How |
|------|------|-----|
| **GOALS.md** | Start of each quarter | Review goals, update constraints, adjust ownership areas |
| **Tasks/active.md** | Weekly | Move completed items to archive, promote from backlog |
| **Knowledge/People/** | After meetings | `/meeting-notes` and `/today` (Fridays) will prompt you |
| **Knowledge/Reference/** | When domain knowledge changes | Update domain files as you learn |
| **Knowledge/Research/** | When competitive landscape shifts | Use `/competitive-update` to add incrementally |
| **CLAUDE.md** | Rarely | Only for structural changes (new folders, new commands) |
| **Templates/** | When formats evolve | Update templates based on what actually works in practice |

## MCP Connections

Priority order for connecting external tools:

1. **Notion** — Meeting data, project pages, biweekly update content
2. **Granola** — Meeting transcripts feed into `/meeting-notes`
3. **Atlassian (Jira/Confluence)** — Engineering ticket creation and sprint tracking
4. **Slack** — Channel scanning, message drafting, search
5. **Figma** — Design implementation and component mapping

## Creating Empty Directories

After cloning, create the working directories the OS expects:

```bash
mkdir -p Tasks Projects Knowledge/People Knowledge/Research Meetings/_1on1s Meetings/standups Meetings/biweekly "Release Notes" _temp Tools
```

## Maintenance Philosophy

- **Increment, don't overhaul.** Update files as you use them, not in batch sessions.
- **Skills should prompt you.** `/meeting-notes` prompts People/ updates, `/prd-draft` prompts decision log entries. Trust the triggers.
- **Backlog is cheap, active is expensive.** Keep `active.md` tight (this week only). Everything else lives in `backlog.md`.
- **Knowledge files are living documents.** If you learn something new, update the relevant file right then.
- **Delete what's stale.** `_temp/` is for throwaway content. Clean it periodically.
