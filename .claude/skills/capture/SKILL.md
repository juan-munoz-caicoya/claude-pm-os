---
name: capture
description: Instant thought capture to inbox with no formatting or questions. Use when user says "capture", "remember this", "quick note", or "add to inbox".
---

# /capture — Quick Thought Capture

## What This Does
Fastest possible path from "I just thought of something" to the OS. No formatting, no questions, no routing. Just capture it.

## Process

1. **Take the input** — whatever follows `/capture`. Can be a sentence, a question, a half-formed idea, a to-do.

2. **Append to `_temp/inbox.md`:**
   - Add a timestamp line: `- [YYYY-MM-DD HH:MM] [the thought exactly as given]`
   - If `_temp/inbox.md` doesn't exist, create it with a header: `# Inbox`
   - Append at the bottom. Never reformat, rewrite, or organize the existing content.

3. **Confirm:** "Captured." — one word. Nothing else.

## Rules
- No questions. Don't ask "where should this go?" or "want me to expand on that?"
- No formatting. Don't clean up the thought, add categories, or restructure it.
- No routing. Routing happens in `/weekly-review`, not here.
- Speed is the point. This skill should feel instant.
