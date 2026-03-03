# PM OS Runbook

How to use the operating system. Keep it simple — talk to the copilot, feed everything back in, keep the scoreboard current.

---

## Daily workflow

**Start your day:** Open Claude Code and talk to the copilot. Say "what should I focus on today?" or just describe what's on your mind. It reads everything — goals, tasks, customer evidence, Spencer's playbook, competitive data — and tells you the one highest-leverage thing to do. No slash command needed, just talk.

**After a customer conversation:** Say "process these meeting notes" or drop the file. The copilot will route you: `/meeting-notes` to extract decisions and actions, then `customer-insights` agent to update customer-evidence.md. The PMF scoreboard stays current.

**After an internal meeting:** `/meeting-notes` for decisions, actions, follow-ups. If it changes priorities, update `Tasks/active.md`.

**Quick capture:** `/capture [thought]` — dumps it to your inbox. No formatting, no friction. Process it later during weekly review.

**When you're stuck:** `/think [topic]` for structured reasoning. Or just tell the copilot what you're stuck on — it'll push you through it.

---

## Weekly workflow

**Friday:** `/weekly-review` — updates the OS, processes your inbox, drafts the team summary, and updates the PMF scoreboard in customer-evidence.md.

**Before biweekly leadership update:** `/status-update` — pulls from active.md and customer-evidence.md, formats for [CEO]/[VP Product]/[CFO].

---

## When you need to produce something

| You need to... | Use |
|---|---|
| Email a customer | `/outreach-draft` — tell it who and what the conversion condition is |
| Slack someone internally | `/slack-message` — tell it recipient and the ask |
| Write a PRD | `/prd-draft` — Socratic, iterative |
| Analyze pricing | `/pricing-analysis` — feed it rail costs + competitor data |
| Think through a trade-off | `/think [topic]` |
| Do a standup | `/standup` |

---

## When you need deep analysis

Tell the copilot what you need. It'll route to the right agent:

- **Strategic question** (trade-offs, prioritization, PMF diagnosis) → strategy agent
- **Customer evidence processing** (new conversation, email thread) → customer-insights agent
- **Competitive or market research** → research agent
- **International payments** → international-payments agent
- **UX flows** → ux-flow-designer agent

---

## Where things live

| What | Where |
|---|---|
| What to do this week | `Tasks/active.md` |
| PMF scoreboard | `Knowledge/Research/customer-evidence.md` header |
| What customers actually say | `Knowledge/Research/customer-conversations/` |
| Industry case studies | `Knowledge/Research/` |
| Who we compete with | `Knowledge/Research/merchant-banking-segments.md` + `competitors.md` |
| How to talk to someone | `Knowledge/People/[name].md` |
| Copilot agent definition | `.claude/agents/copilot.md` |
| All slash commands | `.claude/skills/` |
| All agents | `.claude/agents/` |

---

## The mental model

```
You open Claude Code
        |
  Talk to copilot (default)
        |
  It reads the full OS → gives you one recommendation
        |
  You either do it directly, or it routes you to a skill/agent
        |
  Output flows back into the OS (tasks, evidence, people files)
        |
  PMF scoreboard stays current
```

The OS gets smarter with every conversation you process and every decision you make. The copilot connects the dots across all of it. Your job: talk to customers, make decisions, and feed everything back in.
