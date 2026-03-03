---
name: standup
description: Generates quick daily standup update with did/doing/blockers. Use when user says "standup", "daily update", "what did I do", or "standup notes".
---

# /standup — Daily Standup

## What This Does
Generate a quick standup update: what was done, what's next, any blockers.

## Process

1. **Read current state:**
   - Read `Tasks/active.md` for this week's priorities
   - Check `Projects/` folders for files modified in the last 1-2 days

2. **Ask (optional):**
   - "Anything specific to highlight from yesterday?" (voice or text)
   - "Any blockers to flag?"

3. **Generate standup:**

   **Done:**
   - [What was completed or progressed since last standup]

   **Doing:**
   - [What's the focus today — from active tasks]

   **Blockers:**
   - [Anything blocking progress — or "None"]

4. **Output:**
   - Display inline — short, direct, ready to paste into standup channel
   - No document formatting, no headers beyond Done/Doing/Blockers
