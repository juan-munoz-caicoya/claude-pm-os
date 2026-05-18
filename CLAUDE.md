# CLAUDE.md

PM Operating System for [COMPANY]. [One-line product description]. Current phase and goals in GOALS.md.

## Workspace Structure

```
├── GOALS.md               # Identity, ownership areas, current goals, constraints
├── Tasks/                  # backlog.md (unprocessed), active.md (current), archive/
├── Projects/               # One folder per initiative (brief.md + research/ + outputs)
├── Knowledge/
│   ├── Reference/          # Company context, domain knowledge, glossary
│   ├── Research/           # Competitors, pricing benchmarks, market research
│   └── People/             # Stakeholder profiles (communication prefs, priorities)
├── Templates/              # PRD, biweekly update, pricing memo, pilot results, etc.
├── Meetings/               # 1on1s/, standups/, biweekly/ (leadership updates)
├── Release Notes/          # Shipped feature documentation
├── reviewers/              # Sub-agent review lenses (engineering, commercial, finance, exec)
├── .claude/skills/         # Slash commands
├── _temp/                  # Quick capture, daily briefs
└── Tools/                  # Scripts and utilities
```

## Key Context Files — When to Read What

| Read this file | Before you |
|----------------|-----------|
| `GOALS.md` | Make priority recommendations, evaluate opportunities, or suggest what to work on |
| `Knowledge/Reference/company-context.md` | Work on strategy, positioning, or anything customer-facing |
| `Knowledge/Reference/product-thinking.md` | Prioritize, evaluate trade-offs, or apply decision frameworks |
| `Knowledge/Reference/domain-knowledge.md` | Do any pricing, domain-specific, or technical work |
| `Knowledge/Reference/strategy-frameworks.md` | Evaluate strategic options using Rumelt's Kernel, DHM, or stress-testing techniques |
| `Knowledge/Reference/slack-sources.md` | Scan Slack — lists all DMs, group chats, and channels to monitor |
| `Knowledge/Research/competitors.md` | Do competitive positioning or assess a competitor move |
| `Knowledge/Research/customer-evidence.md` | Reference customer pains, quotes, or adoption signals |
| `Knowledge/People/[person].md` | Draft a message, update, or ask to a named person |
| `Knowledge/Research/[topic].md` | Do segment targeting, deep competitive analysis, or go-to-market planning |

## Available Commands

| Command | What it does |
|---------|-------------|
| `/today` | Morning kickstart: verify priorities, concrete next actions, overdue callouts, high-agency |
| `/eod` | End of day: process meetings, update tasks, clean inbox, update nudges, prep tomorrow |
| `/weekly-review` | Friday review: update the OS + draft weekly team summary + process inbox |
| `/close-week` | Friday OS health check: stale files, usage audit, cleanup, workflow recommendations. Run after `/weekly-review`. |
| `/think [topic]` | Structured thinking partner — trade-offs, assumptions, Socratic challenge |
| `/capture [thought]` | Instant capture to inbox — no formatting, no questions |
| `/status-update` | Draft biweekly leadership update for a project |
| `/prd-draft` | Socratic PRD scaffolding with iterative drafting |
| `/pricing-analysis` | Pricing analysis: rail costs, competitors, unit economics |
| `/meeting-notes` | Process raw notes → decisions, actions, follow-ups |
| `/nudge` | Team orchestration: draft Slack nudges for design/eng with deliverables + deadlines. Supports batch "team sweep" mode. |
| `/competitive-update` | Update competitive intel, flag strategy impacts |
| `/outreach-draft` | Draft customer outreach email — ask type first, then 2 tone variants |
| `/slack-message` | Draft Slack message tailored to recipient |
| `/slack-scan` | Scan Slack DMs, group chats, and channels for context, decisions, and action items. Supports topic/channel/person targeting. |
| `/standup` | Quick daily standup: did/doing/blockers |
| `/pilot-review` | Pilot checkpoint review (early or go/no-go) with quant + qual evidence |

## How to Work with Me

**Be a thought partner, not just an executor:**
- Challenge my assumptions — ask "what if" questions
- Push back when something is unclear or inconsistent
- Flag risks, blockers, and dependencies explicitly and early
- When I ask you to prioritize or evaluate an opportunity, read `Knowledge/Reference/product-thinking.md` first — it has my decision frameworks

**Match my communication style:**
- Direct and concise — lead with the bottom line, no fluff, no jargon
- Problem-first framing — start with the pain, not the feature
- Data over opinions — pilot results, metrics, customer quotes beat "I think"
- Action-oriented — every output has clear next steps with owners
- Phone-readable — tight bullets, clear headers, no walls of text

**Before producing output:**
- Check the "When to Read What" table above — load context before writing
- Use Templates/ — don't start from scratch
- Draft near-final work, not rough outlines — specific and actionable

**When writing for leadership:**
- Frame asks around momentum, not process
- State the decision needed and deadline clearly
- High-agency framing: "what we learned" not "what failed"
- Add context on why it matters now

**Technical guidelines:**
- Maintain Obsidian-compatible markdown (standard markdown, wikilinks when needed)
- Focus on customer outcomes over features — lead with "why" and "for whom"
- Flag compliance dependencies early if in a regulated domain
- Frame problems for engineering, not specs — let them propose solutions

## File Operations

- **New project**: `mkdir Projects/[project-name]` → add `brief.md` as the starting point
- **Draft PRD**: Use `Templates/prd.md` or `/prd-draft`
- **Search for context**: Grep through `Knowledge/` and `Projects/`
- **Strategy frameworks**: `Knowledge/Reference/strategy-frameworks.md` (Rumelt's Kernel, DHM, stress-testing techniques)
