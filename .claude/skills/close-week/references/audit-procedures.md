# Close Week — Detailed Audit Procedures

## 1. Stale File Detection

Check every file in `Knowledge/Reference/` for the `Last updated:` timestamp on line 1.

**Flag if:**
- Timestamp is older than 14 days → "Review and update or confirm still current"
- No timestamp exists → "Missing Last updated timestamp — add one"
- Content contradicts what's in `Tasks/active.md` or recent meeting notes → "Drifting from reality — [specific contradiction]"

Also spot-check:
- `Knowledge/Research/competitors.md` — has the competitive landscape changed?
- `Knowledge/Research/customer-evidence.md` — is the PMF scoreboard current?
- `Knowledge/People/` — are profiles for active collaborators up to date?

## 2. _temp/ Hygiene

Read every file in `_temp/`. Categorize each:

| Category | Action |
|----------|--------|
| **Current week** (today/eod briefs, active working docs) | Keep |
| **Last week** (yesterday's briefs, completed prep docs) | Archive to `Meetings/` or `Projects/` or delete |
| **Older than 2 weeks** | Delete or move to permanent home |
| **Reference material disguised as temp** | Move to `Knowledge/Reference/` |
| **Completed one-off work** (sent emails, finished preps) | Delete |

Present the full list with proposed actions. Don't auto-delete.

## 3. OS Usage Review

Determine what was actually used this week by checking for evidence:

**Skills — check for output files or patterns:**
- `/today` → `_temp/today-*.md` files from this week
- `/eod` → `_temp/eod-*.md` files from this week
- `/standup` → `Meetings/standups/` files from this week
- `/nudge` → `_temp/nudges.md` updates
- `/meeting-notes` → new files in `Meetings/`
- `/slack-message` → `_temp/slack-messages-*.md`
- `/outreach-draft` → outreach drafts in `_temp/` or `Projects/`
- `/status-update` → files in `Meetings/biweekly/`
- `/prd-draft` → new PRDs in `Projects/`
- `/pricing-analysis` → pricing files in `Projects/`
- `/competitive-update` → updates to `Knowledge/Research/competitors.md` or new competitor files
- `/capture` → items in `_temp/inbox.md`
- `/think` → no persistent output, skip
- `/weekly-review` → check if it was run this week
- `/close-week` → this is it

**Agents — check for evidence of use:**
- `copilot` → always active (default)
- `strategy` → check if strategic analysis docs were created
- `research` → check for new Research/ files or Knowledge/ updates from web sources
- `customer-insights` → check for new `customer-conversations/` files or `customer-evidence.md` updates
- `nium-solution-engineer` → check for international payments work
- `ux-flow-designer` → check for UX/design output files

**For unused skills/agents, assess:**
- Was there an opportunity to use it but it was skipped? (e.g., meeting happened but `/meeting-notes` wasn't run)
- Is it not relevant this week? (e.g., no pricing work, so `/pricing-analysis` wasn't needed — that's fine)
- Is it never used and should be reconsidered? (pattern across multiple weeks)

## 4. Workspace Structure Check

Scan for:
- **Empty directories** — should they exist or be removed?
- **Files outside their expected home** — e.g., meeting notes in `_temp/` instead of `Meetings/`, research in `Projects/` instead of `Knowledge/Research/`
- **Projects/ folder health** — any active projects missing a `brief.md`? Any completed projects that should be flagged as archived?
- **CLAUDE.md accuracy** — does the workspace structure description still match reality? Are all referenced directories and files still present?
- **Template drift** — are skills producing output that doesn't match templates? If so, update the template or the skill.

## 5. System Improvement Proposals

Based on this week's actual usage, propose specific edits:

**Skills:**
- Did a skill produce output that needed heavy manual editing? → Propose a prompt change
- Did you use a skill in an unexpected way? → Document the pattern or create a new skill
- Did a skill fail or produce poor results? → Diagnose why and propose a fix
- Is there a recurring manual task that could be a skill? → Propose it

**Agents:**
- Did an agent load context that turned out irrelevant? → Trim its context loading
- Did an agent miss context it should have loaded? → Add it
- Did agent hand-offs work as designed? → Flag issues

**Templates:**
- Did any output diverge significantly from its template? → Update the template
- Is a template unused after 4+ weeks? → Consider removing

**CLAUDE.md / Memory:**
- New conventions that emerged this week → Document them
- Outdated instructions → Update or remove
- New people, projects, or context → Add

## 6. Feature & Workflow Recommendations

Based on observed patterns, recommend improvements the PM isn't currently using:

**Consider recommending:**
- **New MCP integrations** — if the PM is manually doing something an MCP server could automate (e.g., Granola for auto-capturing meetings, Linear/Jira for ticket creation)
- **New skills** — if a manual multi-step process happened 2+ times this week, it's a skill candidate
- **Agent refinements** — if an agent's output was consistently edited in the same way, bake that into the prompt
- **Claude Code features** — new capabilities in recent releases that match the PM's workflow (e.g., background agents, parallel tool calls, new model options)
- **Workflow pattern changes** — if the daily cadence (today → work → eod) has friction points, propose adjustments
- **Automation opportunities** — repetitive file operations, recurring data pulls, standard report generation

**Format each recommendation as:**
- **What:** [specific tool/feature/pattern]
- **Why:** [evidence from this week's usage]
- **Effort:** [how hard to set up — minutes, hours, or needs research]
- **Impact:** [what it saves or improves]

Only recommend things grounded in this week's evidence. No generic "you should try X" without a reason tied to actual usage.
