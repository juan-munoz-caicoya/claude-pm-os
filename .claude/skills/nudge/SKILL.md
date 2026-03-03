---
name: nudge
description: Drafts Slack nudges for design and engineering with specific deliverables and deadlines. Use when user says "nudge", "follow up with", "team sweep", "nudge check", or "remind [person] about".
---

# /nudge — Team Orchestration

Draft Slack nudges to keep design and engineering moving. Not micromanagement — removing ambiguity. Every nudge has a specific deliverable and a deadline.

Also supports batch mode: scan active work for anything stalled and draft all nudges at once.

## Two Modes

### Single Nudge
1. **Ask:** Who and about what? (Or say "nudge check" / "team sweep" for batch mode.)
2. **Load context:** Read `Tasks/active.md`, relevant `Projects/`, `Knowledge/People/[person].md`, `_temp/nudges.md`
3. **Pick nudge type** — see `references/nudge-types.md` for the 5 types and when to use each
4. **Draft two variants** (direct + warmer) using `Templates/slack-message.md`
5. **Output** both variants inline, ready to paste
6. **Log after confirmed sent** — append to `_temp/nudges.md`

### Batch Mode ("nudge check" / "team sweep")
1. Scan `Tasks/active.md`, `Projects/`, `_temp/nudges.md` for stalled work (no progress 3-5 days)
2. For each stalled item: identify person, recommend nudge type, draft both variants
3. Present as batch list. Log only the ones the PM confirms sending.

## Critical Rules

- **Always include a specific deliverable** — never "make progress on"
- **Always include a deadline** — "By EOD Thursday" beats "when you can"
- **Under 100 words** — it's a Slack message, not a brief
- **Engineering:** Frame around the problem, not the solution
- **Design:** Give context on why this matters to the user
- **Never passive-aggressive** — direct and clear beats polite and vague
- **Assume good intent** — people are busy, not lazy. Still hold the line.
- Don't log until the PM confirms it was sent

See `references/nudge-types.md` for person-specific rules and the full type reference.
