# Auto Codex Code Research in Sleep

> This repository is adapted from [Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep). The current Codex-oriented skills and workflow descriptions were modified in Codex rather than maintained upstream, so treat them as a downstream adaptation: review prompts, defaults, model/provider assumptions, and environment requirements carefully before using them in real runs.

This repository packages a Codex-oriented research-paper workflow that goes beyond draft writing. The focus is a real post-draft lifecycle:

- submission preparation
- peer-review simulation
- rebuttal drafting
- review-driven revision
- re-review and resubmission readiness

The repository is intentionally skill-first. Each directory under `skills/` is a reusable workflow module that can be invoked independently or composed into a larger pipeline.

## What Was Added

This repository now includes these core skills:

- `paper-submission`
- `peer-review-claude`
- `paper-rebuttal`
- `paper-revise`
- `paper-review-cycle-claude`
- `research-review-claude`
- `auto-review-loop-claude`
- `auto-paper-improvement-loop-claude`
- `paper-writing`
- `research-pipeline`

The first five are the main additions that make the workflow feel like a real submission lifecycle instead of stopping at "the paper looks good".

## Design Goal

Most paper-generation workflows stop too early:

1. write the draft
2. get one or two review passes
3. polish until the score is high

That is useful, but incomplete. Real research writing usually has four additional phases:

1. package the paper for a real venue
2. simulate or ingest reviewer feedback
3. draft a rebuttal or response letter
4. revise the manuscript while preserving a traceable mapping from reviewer comment to manuscript change

This repository formalizes those phases as first-class skills.

## Workflow

The recommended high-level flow is:

```text
paper-writing
  -> paper-submission
  -> peer-review-claude
  -> paper-rebuttal
  -> paper-revise
  -> peer-review-claude
```

Or, if you want one orchestration layer after the draft exists:

```text
paper-review-cycle-claude
```

### 1. `paper-writing`

Purpose:
- turn a narrative report or plan into a compiled manuscript
- reach a polished draft with figures, references, and improvement rounds

What it does well:
- drafting
- compiling
- improving writing quality
- converging toward a strong paper

What it does not do by itself:
- produce a submission bundle
- simulate multiple reviewers
- generate rebuttal artifacts
- track revision commitments against reviewer comments

### 2. `paper-submission`

Purpose:
- convert a finished manuscript into an auditable submission package

Outputs:
- `submission/SUBMISSION_CHECKLIST.md`
- `submission/SUBMISSION_PACKAGE.md`
- `submission/submission_manifest.json`
- metadata files such as title, abstract, and keywords
- cover letter when relevant

Why this exists:
- a paper is not ready merely because it compiles or scores well in review
- anonymity, page limits, supplements, unresolved citations, and package completeness are real blockers

This skill is the gate between "good draft" and "real submission candidate".

### 3. `peer-review-claude`

Purpose:
- simulate actual peer review rather than only generic critique

Outputs:
- multiple reviewer reports
- score and confidence per reviewer
- meta-review
- author-facing summary of what needs rebuttal vs revision

Why this exists:
- a single review pass often hides disagreement
- multiple reviewer perspectives better expose novelty, methods, and presentation risks

This skill is stricter than a normal manuscript review. It is designed to mimic what happens after submission.

### 4. `paper-rebuttal`

Purpose:
- produce a real response to reviewers

Outputs:
- `rebuttal/RESPONSE_MATRIX.md`
- `rebuttal/REBUTTAL.md`
- `rebuttal/REBUTTAL_SHORT.txt`

Key behavior:
- classify each reviewer comment
- mark each point as accept / partial / decline
- avoid promising changes the paper will not actually receive

Why this exists:
- rebuttal writing is not just tone-polishing
- it requires mapping reviewer concerns to concrete claims, clarifications, and commitments

### 5. `paper-revise`

Purpose:
- turn rebuttal commitments and review feedback into manuscript edits

Outputs:
- `revision/REVISION_PLAN.md`
- `revision/REVISION_LOG.md`
- `revision/CHANGE_MAP.md`

Key behavior:
- prioritize unsupported claims, missing evidence framing, and structural weaknesses
- maintain a durable map from reviewer point to manuscript action
- avoid silent drift away from rebuttal commitments

Why this exists:
- many workflows revise the paper but lose the traceability of why each change happened
- that makes later re-review and journal revision handling much weaker

### 6. `paper-review-cycle-claude`

Purpose:
- run the full closed loop after the draft exists

Flow:

```text
paper-submission
  -> peer-review-claude
  -> paper-rebuttal
  -> paper-revise
  -> peer-review-claude
```

Outputs:
- cycle state
- cycle summary
- per-phase subdirectories

This is the easiest skill to invoke if the goal is:
"Take this paper through a realistic review / rebuttal / revise cycle."

## Philosophy

This repository is built around a few explicit principles:

- Do not optimize only for review score.
- Fix before re-review.
- If a core claim breaks, recalibrate the narrative instead of hiding the weakness.
- Preserve raw reviewer artifacts before summarizing them.
- Keep accepted, partially accepted, and declined reviewer comments explicit.
- Separate writing quality from submission readiness.

Those principles matter because paper workflows often fail in predictable ways:

- polishing a broken story
- treating reviewer confusion as always the reviewer’s fault
- writing a rebuttal that promises edits never implemented
- re-running review without actually fixing the draft
- declaring a paper "ready" without checking submission logistics

## Repository Layout

```text
skills/
├── paper-submission/
├── peer-review-claude/
├── paper-rebuttal/
├── paper-revise/
├── paper-review-cycle-claude/
├── research-review-claude/
├── auto-review-loop-claude/
├── auto-paper-improvement-loop-claude/
├── paper-writing/
└── research-pipeline/
```

## Suggested Usage Patterns

### Pattern A: Finish a draft, then prepare a real submission

```text
paper-writing -> paper-submission
```

Use this when:
- the draft is already strong
- you mainly need packaging, checks, and venue-facing artifacts

### Pattern B: Stress-test a draft before submission

```text
paper-writing -> peer-review-claude -> paper-revise -> peer-review-claude
```

Use this when:
- you want reviewer-style pressure before real submission
- the main need is manuscript improvement rather than rebuttal practice

### Pattern C: Full simulated review lifecycle

```text
paper-writing -> paper-review-cycle-claude
```

Use this when:
- you want the whole post-draft process
- you want reviewer reports, rebuttal, revision, and re-review as separate artifacts

### Pattern D: Real journal revision or actual review response

```text
paper-rebuttal -> paper-revise
```

Use this when:
- real reviewer comments already exist
- you do not need simulated review, only response and implementation

## Why Claude-Based Reviewer Skills Are Separate

The repository distinguishes:

- general improvement loops
- formal reviewer simulation
- rebuttal drafting
- revision implementation

That separation is deliberate.

`research-review-claude` and `auto-review-loop-claude` are useful for critique and iterative improvement. But they are not enough by themselves to represent:

- reviewer plurality
- response letters
- submission gating
- revision traceability

That is why the repository adds dedicated skills instead of overloading one generic "review" skill.

## Practical Outcome

With this repository, the research workflow no longer ends at:

"The paper looks good."

It can now proceed to:

"The paper has a submission package, reviewer reports, a rebuttal, a change map, a revision log, and a second-round review assessing whether the changes actually resolved the blockers."

That is the level of process needed for a true submission / review / rebuttal / revise loop.
