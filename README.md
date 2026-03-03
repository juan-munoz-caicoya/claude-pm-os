# Claude PM OS

PM operating system for Claude Code — slash commands, templates, workflows, and AI reviewer agents.

## What This Is

A ready-to-use operating system for product managers using [Claude Code](https://claude.com/claude-code). Clone it, fill in your company context, and start running.

It gives you:
- **16 slash commands** for daily PM workflows (`/today`, `/eod`, `/think`, `/prd-draft`, `/meeting-notes`, etc.)
- **12 templates** for PRDs, pricing memos, status updates, outreach emails, and more
- **6 workflow specs** that define step-by-step processes for recurring work
- **4 AI reviewer lenses** (engineering, commercial, finance, executive) that critique your outputs before you ship them
- **Reference frameworks** for strategy (Rumelt, DHM), product thinking, and pilot methodology

## Quick Start

```bash
# 1. Clone into your working directory
git clone https://github.com/juan-munoz-caicoya/claude-pm-os.git my-pm-workspace
cd my-pm-workspace

# 2. Create working directories
mkdir -p Tasks Projects Knowledge/People Knowledge/Research \
  Meetings/_1on1s Meetings/standups Meetings/biweekly \
  "Release Notes" _temp Tools

# 3. Fill in your context
# Edit GOALS.md with your role, goals, and constraints
# Edit CLAUDE.md header with your company and product area

# 4. Optional: copy global preferences
cp global-claude.md ~/.claude/CLAUDE.md

# 5. Open Claude Code from this directory
claude
```

Then try `/today` to see it in action.

## What's Inside

```
├── CLAUDE.md                    # OS config — slash commands, triggers, behavioral rules
├── GOALS.md                     # Your identity, goals, and constraints (fill this in)
├── SETUP-GUIDE.md               # Detailed setup and customization guide
├── global-claude.md             # Personal preferences (copy to ~/.claude/CLAUDE.md)
├── .claude/skills/              # 16 slash commands
│   ├── today/                   # Morning kickstart
│   ├── eod/                     # End-of-day shutdown
│   ├── weekly-review/           # Friday OS update + team summary
│   ├── close-week/              # Friday OS health check
│   ├── think/                   # Structured thinking partner
│   ├── capture/                 # Instant inbox capture
│   ├── status-update/           # Biweekly leadership update
│   ├── prd-draft/               # Socratic PRD creation
│   ├── pricing-analysis/        # Pricing + unit economics
│   ├── meeting-notes/           # Notes → decisions + actions
│   ├── nudge/                   # Team follow-up drafts
│   ├── competitive-update/      # Competitive intel updates
│   ├── outreach-draft/          # Customer email drafts
│   ├── slack-message/           # Recipient-aware Slack drafts
│   ├── slack-scan/              # Slack channel/DM scanning
│   └── standup/                 # Daily standup generator
├── Templates/                   # 12 ready-to-use templates
├── Workflows/                   # 6 step-by-step process specs
├── reviewers/                   # 4 AI reviewer lenses
└── Knowledge/Reference/         # Strategy + product frameworks
```

## Customization

Everything with `[COMPANY]`, `[CEO]`, `[CFO]`, etc. is a placeholder. Replace with your actual context:

1. **GOALS.md** — Your role, goals, constraints, strategic context
2. **CLAUDE.md** — Company name, product area, "When to Read What" table
3. **Knowledge/People/** — Add files for stakeholders you interact with
4. **Knowledge/Reference/** — Add domain knowledge specific to your industry
5. **Knowledge/Research/** — Add competitive intel, market research
6. **reviewers/** — Adjust reviewer lenses to match your leadership's priorities

See `SETUP-GUIDE.md` for the full customization guide.

## MCP Connections

The OS works best with these MCP servers connected:
- **Notion** — Meeting data, project pages
- **Granola** — Meeting transcripts
- **Atlassian** — Jira/Confluence
- **Slack** — Channel scanning, message drafting
- **Figma** — Design implementation

## Philosophy

- **Increment, don't overhaul.** Update files as you use them.
- **Skills prompt you.** `/meeting-notes` prompts People/ updates, `/prd-draft` prompts decision logs.
- **Backlog is cheap, active is expensive.** Keep `Tasks/active.md` tight.
- **Knowledge is living.** Update reference files when you learn something new.
- **High agency.** Proposals not questions, experiments not debates, "what we learned" not "what failed."

## License

MIT
