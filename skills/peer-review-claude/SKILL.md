---
name: peer-review-claude
description: Run a formal peer-review simulation with Claude for a paper submission. Use when the user says "peer review", "simulate reviewers", "conference review", "mock review", "review this submission", "审稿", or wants reviewer-style scores, strengths, weaknesses, questions, and a meta-review.
---

# Peer Review with Claude

Run a reviewer-style evaluation for: **$ARGUMENTS**

This skill is stricter than a generic manuscript critique. It aims to simulate actual paper review artifacts:
- reviewer reports
- scores
- confidence
- questions for authors
- a meta-review or decision summary

## Inputs

1. Paper PDF or manuscript text
2. Target venue or journal standard
3. Optional review history
4. Optional known constraints:
   - rebuttal window
   - page limit
   - available extra experiments

## Output Files

Save reviews in a dedicated folder:

```text
peer_review/
├── reviewer_1.md
├── reviewer_2.md
├── reviewer_3.md
├── meta_review.md
├── review_summary.md
└── review_state.json
```

## Workflow

### Step 1: Assemble the review packet

Include:
- title and abstract
- manuscript text or selected sections
- target venue
- any limits on what reviewers may assume

Prefer self-contained prompts.

### Step 2: Generate multiple reviewer perspectives

Run at least 3 Claude review passes when the task is substantial:
- Reviewer 1: novelty and positioning
- Reviewer 2: technical soundness / methods
- Reviewer 3: experiments, clarity, and presentation

Use separate non-interactive Claude calls and save each raw output verbatim.

### Step 3: Force a stable review format

Ask each reviewer for:
1. Summary
2. Strengths
3. Weaknesses
4. Questions for authors
5. Score
6. Confidence
7. Recommendation: accept / weak accept / borderline / weak reject / reject

Do not ask for only generic prose.

### Step 4: Write a meta-review

After the three reviews, synthesize:
- consensus strengths
- consensus blockers
- disagreements between reviewers
- likely decision if submitted today
- smallest revision package that changes the decision

Save this to `meta_review.md`.

### Step 5: Produce an author-facing summary

Write `review_summary.md` with:
- score table
- top 3 blockers
- what needs rebuttal vs what needs actual revision
- whether the next move should be `/paper-rebuttal`, `/paper-revise`, or `/paper-submission`

## Key Rules

- Use Claude for the external review, not for silent rewriting.
- Preserve each reviewer as a separate artifact before synthesizing.
- Prefer disagreement visibility over flattening everything into one score.
- If the user wants a generic single critique, `/research-review-claude` is enough.
- If the user wants the full loop of review → rebuttal → revise → re-review, use `/paper-review-cycle-claude`.
