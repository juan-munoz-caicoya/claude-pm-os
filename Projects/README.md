# Projects

One folder per active initiative.

## Convention

```
Projects/
  my-initiative/
    brief.md            # Why this exists, current state, links
    decision-log.md     # Copy from Templates/decision-log.md when decisions start
    research/           # Supporting research, customer notes, vendor docs
    prd.md              # If formal requirements exist
    [other artifacts]   # Pricing memos, pilot reviews, etc.
```

## Workflow

1. **Start:** `mkdir Projects/[name]` → drop a `brief.md` with Problem / Strategic Context / Key Decisions / Related Files
2. **Develop:** Skills like `/prd-draft`, `/pricing-analysis`, `/status-update`, `/pilot-review` all read from `Projects/[name]/` and write back into it
3. **Decisions:** Add `decision-log.md` (from `Templates/decision-log.md`) when go/no-go, pricing, or scope decisions start landing
4. **Archive:** When a project ships or gets killed, move the folder to `Projects/_archive/` or add a "Status: Archived" line to `brief.md`

## See also
- `Templates/prd.md` and `Templates/prd-light.md` — for formal requirements
- `Templates/one-pager.md` — for early proposals
- `Templates/decision-log.md` — for decision tracking
- `Templates/pilot-results.md` — for pilot checkpoint reviews
