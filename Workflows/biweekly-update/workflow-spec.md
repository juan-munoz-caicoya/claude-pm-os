# Workflow: Biweekly Leadership Update

## Trigger
Every two weeks before the banking bi-weekly meeting, or when `/status-update` is invoked.

## Inputs Needed
- Which project to update (ask if not specified)
- Any raw notes or voice input about what happened

## Process

### Step 1: Gather Context
- Read the relevant `Projects/` folder for recent changes and deliverables
- Read the most recent biweekly update in `Meetings/biweekly/` for previous metrics and status
- Read `GOALS.md` for current strategic priorities

### Step 2: Review Metrics
- Pull current metrics from the previous update's scorecard
- Ask for updated numbers if not available in files
- Calculate deltas from previous period

### Step 3: Draft Update
- Use `Templates/biweekly-update.md`
- Fill in: Goal, Phase table, Scorecard, Progress on initiatives, Next sprint goals
- Populate Risks/Decisions/Asks table — sort by urgency (🔴 first, then 🟡, then ⚪)
- Keep updates output-focused: what shipped or moved, not what was worked on

### Step 4: Review Through Executive Lens
- Apply `reviewers/executive.md` perspective
- Check: Would the [CEO] find this useful? Is the decision/ask clear?
- Ensure high-agency framing: "what we learned" not "what failed"
- Verify phone-readability: tight bullets, clear headers

### Step 5: Finalize
- Share as pre-read in Slack before the meeting
- Send link separately to [CFO] if they might miss the pre-read
- After meeting: add "Decision / Outcome" column to Risks/Decisions/Asks table

## Output
- Completed update saved to `Meetings/biweekly/[date] Banking Bi-weekly update.md`
- Slack-ready version for pre-read sharing

## Quality Checks
- [ ] Every initiative has a status color and one-line update
- [ ] Scorecard shows deltas from previous period
- [ ] Risks/Decisions/Asks sorted by urgency
- [ ] No walls of text — every section is scannable
- [ ] Decision asks have clear recommendations, not open-ended questions
