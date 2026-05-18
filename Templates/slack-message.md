# Slack Message

---

## Direct Variant (status update, request, FYI)

<!-- No header. No greeting. Chat-ready — paste directly into Slack. -->

[Context in 1 sentence — what this is about]

[The update, ask, or information — be specific]

[Next step or ask — what you need from them, by when]

---

## Warmer Variant (relationship-building, sensitive topic)

<!-- Slightly softer opening. Still concise. Still chat-ready. -->

Hey [Name] — [brief context or acknowledgment]

[The substance — update, question, or ask]

[Clear next step]

---

## Instructions for Claude

When running `/slack-message`:
1. Ask: Who is the recipient? What's the message about?
2. Read `Knowledge/People/[recipient].md` for their communication preferences and context
3. Draft both variants — Direct for routine updates/asks, Warmer for sensitive or relationship-dependent messages
4. Principles:
   - **No document formatting** — this is a chat message, not a memo
   - **No greetings or sign-offs** unless the Warmer variant calls for it
   - **One message, one purpose** — don't combine multiple asks
   - **Adapt tone to recipient** — the People/ file tells you how they prefer to receive information
   - **Under 100 words** — if it's longer, it should be a document, not a Slack message
5. If the recipient doesn't have a People/ file, draft with the user's default direct style (see `global-claude.md` / `~/.claude/CLAUDE.md` and `GOALS.md`)
