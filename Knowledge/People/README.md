# People Profiles

One file per stakeholder you interact with regularly. Used by `/slack-message`, `/today`, `/nudge`, `/eod`, and others to tailor tone and surface what matters to each person.

## File naming
- `firstname-lastname.md` (lowercase, hyphenated)
- Or just `firstname.md` if unambiguous

## Recommended structure

```markdown
# [Name]

**Role:** [Title]
**Reports to:** [Manager]
**Working relationship:** [How often you interact, how you typically work together]

## What they care about
- [Outcome / metric 1]
- [Outcome / metric 2]

## Communication style
- **Preferred channel:** [Slack DM / async doc / call / email]
- **Tone:** [Direct / warm / formal / technical]
- **Format:** [Bullets / prose / numbers-first / story-first]
- **Pet peeves:** [Things that make them disengage]

## Decision-making style
- [How they decide — data-driven, gut, consensus-seeking, async-first, etc.]
- [What they need to say yes — pre-reads, demos, customer quotes, etc.]

## Current priorities
- [What's on their plate right now]
- [What they're worried about]

## Recent context
- [YYYY-MM-DD]: [Notable thing learned about how they work or what they think]
```

Add to a profile incrementally as you learn. `/meeting-notes` will prompt you to update People/ files after meetings.
