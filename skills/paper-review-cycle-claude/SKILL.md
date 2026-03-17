---
name: paper-review-cycle-claude
description: Run the full submission-review-rebuttal-revise loop for a paper using Claude as the external reviewer. Use when the user says "full review cycle", "submission review rebuttal revise", "投稿审稿回复修稿", "simulate submission and rebuttal", or wants a true paper lifecycle beyond just drafting the manuscript.
---

# Paper Review Cycle with Claude

Run a complete post-draft paper lifecycle for: **$ARGUMENTS**

This skill fills the gap between "paper is written" and "paper has survived realistic review pressure". It chains:

```text
/paper-submission -> /peer-review-claude -> /paper-rebuttal -> /paper-revise -> /peer-review-claude
```

## Outputs

Create or update a `review_cycle/` directory:

```text
review_cycle/
├── cycle_state.json
├── cycle_summary.md
├── submission/
├── peer_review_round1/
├── rebuttal/
├── revision/
└── peer_review_round2/
```

## Workflow

### Phase 1: Submission Gate

Run `/paper-submission` first.

If the submission package still has `FAIL` blockers, stop and fix them before simulated review.

### Phase 2: Formal Peer Review

Run `/peer-review-claude` and preserve:
- reviewer reports
- meta-review
- review summary

### Phase 3: Rebuttal

Run `/paper-rebuttal` on the round-1 reviews.

The rebuttal should separate:
- misunderstanding corrections
- revision commitments
- declined requests

### Phase 4: Revision

Run `/paper-revise` using the review files plus the rebuttal commitments.

### Phase 5: Re-review

Run `/peer-review-claude` again on the revised manuscript.
Ask explicitly:
- which round-1 blockers are resolved
- which remain
- whether the paper is now submission-ready or resubmission-ready

### Phase 6: Cycle Summary

Write `cycle_summary.md` with:
- round-1 decision tendency
- key rebuttal themes
- major revisions made
- round-2 decision tendency
- remaining blockers
- recommendation: submit / revise more / pivot venue

## Key Rules

- Do not optimize only for score. If a core claim breaks, pivot the narrative.
- Fix before re-review. Do not re-run review on the same unresolved draft unless the user explicitly wants a second opinion.
- Keep accepted, partially accepted, and declined reviewer comments explicit.
- Preserve all raw review files; never replace them with summary only.
- If the paper is already in a real journal revision stage, adapt the same loop but keep reviewer numbering and response format faithful to the actual decision letter.
