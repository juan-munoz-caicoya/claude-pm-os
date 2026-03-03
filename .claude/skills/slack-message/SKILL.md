---
name: slack-message
description: Drafts Slack messages tailored to the recipient's communication style using their People profile. Use when user says "slack message", "message [person]", "draft a message to", or "write to [person] on slack".
---

# /slack-message — Slack Message Drafter

## What This Does
Draft a Slack message tailored to the recipient's communication style, using their People/ profile.

## Process

1. **Ask:** Who is the recipient? What's the message about?

2. **Read recipient profile:**
   - Read `Knowledge/People/[recipient].md` for communication preferences, what they care about, and how they prefer to receive information
   - If no People/ file exists, use the PM's default direct style

3. **Draft using `Templates/slack-message.md`:**
   - **Direct variant:** For routine updates, requests, FYIs — no greeting, no sign-off, chat-ready
   - **Warmer variant:** For sensitive topics or relationship-building — softer opening, still concise

4. **Adapt to recipient:**
   - [CEO]: frame around momentum, strategic impact, be bold
   - [CFO]: lead with numbers, share docs upfront, no surprises
   - [Head of Eng]: frame the problem, let them propose solutions
   - [VP Product]: strategic framing, long-term thinking
   - [Ops Director]: specific details, operational clarity
   - [Compliance/Legal]: compliance angle, loop in early, be precise

5. **Quality check:**
   - Under 100 words (if longer, it should be a document)
   - One message, one purpose
   - No document formatting — this is a chat message

6. **Output:**
   - Both variants displayed inline, ready to paste into Slack
