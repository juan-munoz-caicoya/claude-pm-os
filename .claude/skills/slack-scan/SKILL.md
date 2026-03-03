---
name: slack-scan
description: Scans Slack channels, DMs, and group chats for context, decisions, and action items. Use when user says "slack scan", "catch me up", "what happened in slack", "scan slack", or "what did I miss".
---

# /slack-scan — Slack Context Gatherer

Ad-hoc Slack scan. Use when you need to catch up on what's happening, gather context for a task, or find specific information from Slack conversations.

## Modes

### Default: Full scan
Scan all sources from `Knowledge/Reference/slack-sources.md` for recent activity.

### Targeted: Specific scope
If the PM specifies a channel, person, topic, or time range, narrow the scan accordingly.

Examples:
- `/slack-scan international payments` → search all sources for "international payments"
- `/slack-scan #banking-team` → read recent messages from that channel
- `/slack-scan [person]` → read DMs + group chats with that person
- `/slack-scan last 3 days` → scan all sources for the last 3 days

## Process

1. **Determine scope:**
   - If no argument given: scan all sources from `Knowledge/Reference/slack-sources.md`, last 24 hours
   - If argument given: narrow to the specified channel/person/topic/timeframe

2. **Scan using Slack MCP tools:**
   - `slack_read_channel` — read channel messages
   - `slack_read_thread` — follow up on threads with replies
   - `slack_search_public_and_private` — search by topic/keyword
   - `slack_search_channels` — find channels by name
   - `slack_search_users` — find users by name
   - `slack_read_user_profile` — get user details

3. **Extract and organize:**
   - **Decisions made** — anything decided that affects banking work
   - **Action items for the PM** — things assigned, requested, or waiting on the PM
   - **Needs response** — unanswered questions or requests directed at the PM
   - **Blockers raised** — issues flagged by anyone on the team
   - **Knowledge updates** — new information about customers, vendors, competitors, domain
   - **Context** — important discussions that inform current work

4. **Output:**
   - Display inline, organized by category above
   - Keep it scannable — bullets, not paragraphs
   - For each item: who said it, where (channel/DM), and what it means

5. **Propose Knowledge/ updates:**
   - If any findings should update Knowledge/ files, propose the edits
   - Show diffs, wait for approval

## Critical Rules

- Always read `Knowledge/Reference/slack-sources.md` first for the source list
- Scan all listed DMs, group chats, and channels — no filtering
- Follow threads when they have replies — don't just read top-level messages
- If a topic search returns results from unlisted channels, include them
- Don't auto-edit any files — always propose and wait for approval
