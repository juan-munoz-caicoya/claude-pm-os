# Claude PM OS

PM operating system for Claude Code — slash commands, templates, and AI reviewer agents.

A ready-to-use operating system for product managers using [Claude Code](https://claude.com/claude-code). Clone it, fill in your company context, and start running.

It gives you:
- **17 slash commands** for daily PM workflows (`/today`, `/eod`, `/think`, `/prd-draft`, `/meeting-notes`, `/pilot-review`, etc.)
- **13 templates** for PRDs, pricing memos, status updates, outreach emails, pilot reviews, and more
- **4 AI reviewer lenses** (engineering, commercial, finance, executive) that critique your outputs before you ship them
- **Reference frameworks** for strategy (Rumelt, DHM) and product thinking

## Quick Start

```bash
# 1. Clone into your working directory
git clone https://github.com/juan-munoz-caicoya/claude-pm-os.git my-pm-workspace
cd my-pm-workspace

# 2. Optional: copy global preferences (style, working preferences across all projects)
cp global-claude.md ~/.claude/CLAUDE.md

# 3. Open Claude Code from this directory
claude
```

Then try `/today` to see it in action.

All workspace folders (`Tasks/`, `Projects/`, `Meetings/`, `_temp/`, etc.) ship with the template — no manual `mkdir` needed. See `examples/` for filled-in versions of every customizable file.

## What's Inside

```
├── CLAUDE.md                    # OS config — slash commands, triggers, behavioral rules
├── GOALS.md                     # Your identity, goals, and constraints (fill this in)
├── global-claude.md             # Personal preferences (copy to ~/.claude/CLAUDE.md)
├── .claude/skills/              # 17 slash commands
│   ├── today/                   # Morning kickstart
│   ├── eod/                     # End-of-day shutdown
│   ├── weekly-review/           # Friday OS update + team summary
│   ├── close-week/              # Friday OS health check
│   ├── think/                   # Structured thinking partner
│   ├── capture/                 # Instant inbox capture
│   ├── status-update/           # Biweekly leadership update
│   ├── prd-draft/               # Socratic PRD creation
│   ├── pricing-analysis/        # Pricing + unit economics
│   ├── pilot-review/            # Pilot checkpoint review
│   ├── meeting-notes/           # Notes → decisions + actions
│   ├── nudge/                   # Team follow-up drafts
│   ├── competitive-update/      # Competitive intel updates
│   ├── outreach-draft/          # Customer email drafts
│   ├── slack-message/           # Recipient-aware Slack drafts
│   ├── slack-scan/              # Slack channel/DM scanning
│   └── standup/                 # Daily standup generator
├── Templates/                   # 13 ready-to-use templates
├── reviewers/                   # 4 AI reviewer lenses
├── Knowledge/                   # Reference, Research, People (stubs to fill in)
├── Tasks/                       # active.md + backlog.md, scaffolded
├── Projects/                    # One folder per initiative (see Projects/README.md)
├── Meetings/                    # 1on1s/, standups/, biweekly/
├── Release Notes/               # Shipped-feature docs
├── _temp/                       # Inbox, nudges, daily briefs (most output gitignored)
├── Tools/                       # Optional scripts
└── examples/                    # Filled-in samples to learn from
```

## Customize in This Order

Look at `examples/` alongside each step — every file has a worked example showing what "filled-in" looks like in practice.

1. **`GOALS.md`** — Your north star. Every skill references it. Fill this in before anything else.
   → `examples/GOALS.example.md`
2. **`CLAUDE.md`** — Update the header line (line 3) with your company and product area. Update the "When to Read What" table as you add context files.
3. **`Knowledge/Reference/company-context.md`** — Replace stub content with real positioning, strategic priorities, brand voice.
4. **`Knowledge/Reference/domain-knowledge.md`** — Industry mechanics, cost structure, compliance context.
5. **`Knowledge/Reference/slack-sources.md`** — List the channels, DMs, and group chats `/slack-scan` should monitor.
6. **`Knowledge/Research/competitors.md`** — Your real competitors.
7. **`Knowledge/Research/customer-evidence.md`** — Start populating as you do customer conversations.
8. **`Knowledge/People/[name].md`** — One file per stakeholder you interact with regularly.
   → `examples/person.example.md` and `Knowledge/People/README.md`
9. **`Tasks/active.md`** — Update weekly with current priorities.
   → `examples/active.example.md`
10. **`reviewers/*.md`** — Customize each reviewer lens to match your leadership's actual questions and red flags.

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

## Add a New Project

1. `mkdir Projects/[project-name]/`
2. Drop a `brief.md` — Problem, Strategic Context, Key Decisions, Related Files (`examples/project/brief.md`)
3. Add `decision-log.md` (from `Templates/decision-log.md`) when decisions start landing (`examples/project/decision-log.md`)
4. The project is automatically picked up by `/today`, `/status-update`, `/prd-draft`, `/pilot-review`, and other skills

## Evolve the OS

| What | When | How |
|------|------|-----|
| `GOALS.md` | Start of each quarter | Review goals, update constraints, adjust ownership areas |
| `Tasks/active.md` | Weekly | Move completed items to archive, promote from backlog |
| `Knowledge/People/` | After meetings | `/meeting-notes` and `/today` will prompt you |
| `Knowledge/Reference/` | When domain knowledge changes | Update domain files as you learn |
| `Knowledge/Research/` | When competitive landscape shifts | Use `/competitive-update` to add incrementally |
| `CLAUDE.md` | Rarely | Only for structural changes (new folders, new commands) |
| `Templates/` | When formats evolve | Update templates based on what actually works in practice |

## MCP Connections

The OS works best with these MCP servers connected. Priority order:

1. **Notion** — Meeting data, project pages, biweekly update content
2. **Granola** — Meeting transcripts feed into `/meeting-notes` and `/eod`
3. **Atlassian (Jira/Confluence)** — Engineering ticket creation and sprint tracking
4. **Slack** — Channel scanning, message drafting, search
5. **Figma** — Design implementation and component mapping

None of these are required — the OS works without them. Connect what you actually use.

## Philosophy

- **Increment, don't overhaul.** Update files as you use them, not in batch sessions.
- **Skills should prompt you.** `/meeting-notes` prompts People/ updates, `/prd-draft` prompts decision log entries. Trust the triggers.
- **Backlog is cheap, active is expensive.** Keep `Tasks/active.md` tight (this week only). Everything else lives in `backlog.md`.
- **Knowledge files are living documents.** If you learn something new, update the relevant file right then.
- **High agency.** Proposals not questions, experiments not debates, "what we learned" not "what failed."

## License

MIT
