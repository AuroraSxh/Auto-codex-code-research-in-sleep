---
name: paper-revise
description: Revise a manuscript after reviews or rebuttal commitments. Use when the user says "revise paper", "revise after review", "修稿", "implement reviewer comments", "resubmission revision", or wants the manuscript changed in response to reviews and tracked in a revision log.
---

# Paper Revise

Revise the manuscript for: **$ARGUMENTS**

This skill converts review feedback and rebuttal commitments into actual manuscript edits and a revision log.

## Inputs

1. Current manuscript source
2. Review files and/or `rebuttal/RESPONSE_MATRIX.md`
3. Optional rebuttal text
4. Optional venue constraints for resubmission

## Output Files

```text
revision/
├── REVISION_PLAN.md
├── REVISION_LOG.md
├── CHANGE_MAP.md
└── REVISION_STATE.json
```

## Workflow

### Step 1: Build the revision plan

Translate each accepted or partial reviewer point into:
- manuscript section(s) affected
- required change type
- evidence needed
- whether a new experiment is required or whether reframing is enough

Save this to `REVISION_PLAN.md`.

### Step 2: Edit the manuscript

Prioritize:
1. unsupported claims
2. unclear methods
3. missing evidence framing
4. figure/table/citation problems
5. low-value style comments

Preserve the paper's structure unless restructuring is clearly necessary.

### Step 3: Maintain a change map

Write `CHANGE_MAP.md` as:
- Reviewer point
- Action taken
- File/section changed
- Whether fully resolved, partially resolved, or declined

### Step 4: Maintain the revision log

Write `REVISION_LOG.md` with a narrative summary of:
- major edits
- claims softened or reframed
- experiments added or declined
- reviewer requests explicitly not adopted and why

### Step 5: Re-run validation

After revising:
- recompile if it is a paper source tree
- check citations and references
- if the user wants external reassessment, hand off to `/peer-review-claude` or `/research-review-claude`

## Key Rules

- Do not silently drift away from rebuttal commitments.
- Prefer claim calibration and clearer framing over gratuitous content expansion.
- If a reviewer request cannot be satisfied honestly, revise the narrative instead of faking compliance.
- Keep a durable mapping from reviewer comment to manuscript action.
