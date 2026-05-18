# Nudge Types & Person-Specific Rules

## Nudge Types

| Type | When to use | Core pattern |
|------|------------|--------------|
| **Status check** | Haven't heard anything, need visibility | "Where are we on [X]? Need an update by [day]." |
| **Unblock** | Something has gone quiet, might be stuck | "I noticed [X] might be stuck. What do you need from me to move it forward?" |
| **Direction** | Need to give clear instructions | "Here's what I need on [X]: [specific deliverable] by [date]. Here's why." |
| **Accountability** | Something slipped past a deadline | "We agreed on [X] by [date]. That was [N] days ago. What's the status?" |
| **Praise + push** | Someone delivered, keep momentum | "Great work on [X]. Next thing I need: [Y] by [date]." |

## Role-Specific Defaults

Use these as defaults when no `Knowledge/People/[name].md` file exists. Always prefer the People file when one is present.

- **Engineering manager / TL:** Frame around priorities and trade-offs, not just deadlines. If they're new, help them succeed by making the priority stack clear.
- **Designer:** Give context on why this matters to the user. Connect their work to customer evidence, not just the spec.
- **Head of Engineering / senior eng leader:** Escalation only. Don't nudge on small things. Use for blockers, pattern issues, or when something needs their authority to unblock.
- **Anyone else:** Read their `Knowledge/People/` file and adapt. If no file exists, default to the PM's direct style from `GOALS.md` / `global-claude.md`.

## Drafting Rules

Both variants use `Templates/slack-message.md` structure:
- **Direct variant** — for routine nudges, clear and fast
- **Warmer variant** — for sensitive situations or when the relationship needs care

Orchestration-specific rules (apply to both variants):
- **Always include a specific deliverable** — never "make progress on." Say what *done* looks like.
- **Always include a deadline** — even soft. "By EOD Thursday" beats "when you can."
- **Engineering messages:** Frame around the problem, not the solution. Let them figure out how.
- **Design messages:** Give context on why this matters to the user and the intent. Designers need the why, not just the task.
- **Under 100 words** — it's a Slack message, not a brief.

## Logging Format

After the PM confirms they sent a nudge, append to `_temp/nudges.md`:

```
## [Date]
- **Who:** [Name]
- **What:** [Specific deliverable asked for]
- **Type:** [Status check / Unblock / Direction / Accountability / Praise + push]
- **Response expected by:** [Date]
- **Status:** Sent
```

## Batch Mode Output Format

```
Team Sweep — [Date]

1. [Person] — [Topic] — [Recommended nudge type]
   Direct: [message]
   Warmer: [message]

2. [Person] — [Topic] — [Recommended nudge type]
   Direct: [message]
   Warmer: [message]
```

The PM picks which ones to send. Log only the ones they confirm.

## Tone

- **Never passive-aggressive.** Direct and clear beats polite and vague.
- **Assume good intent** — people are busy, not lazy. But still hold the line.
- **Respectful but direct** — you're removing ambiguity, not micromanaging.
- **Accountability nudges:** State the facts (what was agreed, when, how long ago). Don't add emotional charge. The facts do the work.
