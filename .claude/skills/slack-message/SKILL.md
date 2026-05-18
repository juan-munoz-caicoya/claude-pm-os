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

4. **Adapt to recipient by role:**
   The recipient's `People/` file should override this, but as defaults if no file exists:
   - **CEO / founder:** frame around momentum and strategic impact, be bold
   - **CFO / finance lead:** lead with numbers, share docs upfront, no surprises
   - **Engineering lead:** frame the problem, let them propose solutions
   - **Product peer / leader:** strategic framing, long-term thinking
   - **Ops / GTM lead:** specific details, operational clarity
   - **Compliance / legal:** compliance angle, loop in early, be precise
   - **Designer:** give user-context and intent, not just the task
   - **Customer:** see `/outreach-draft` instead

5. **Quality check:**
   - Under 100 words (if longer, it should be a document)
   - One message, one purpose
   - No document formatting — this is a chat message

6. **Output:**
   - Both variants displayed inline, ready to paste into Slack
