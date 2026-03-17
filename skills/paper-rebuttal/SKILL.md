---
name: paper-rebuttal
description: Draft a reviewer rebuttal or author response from review comments and the current manuscript. Use when the user says "rebuttal", "response to reviewers", "author response", "回复审稿人", "review response", or wants a structured response letter tied to actual reviewer comments.
---

# Paper Rebuttal

Draft a concrete rebuttal for: **$ARGUMENTS**

This skill handles the author-response phase. It is not only prose drafting; it also builds a response matrix so the rebuttal stays tied to actual reviewer comments and to changes you will or will not make.

## Inputs

1. Reviewer files or pasted reviews
2. Current manuscript
3. Review standard:
   - conference rebuttal
   - journal response letter
   - revision cover letter
4. Hard constraints:
   - word or character limit
   - number of reviewers
   - whether new experiments were run

## Output Files

```text
rebuttal/
├── RESPONSE_MATRIX.md
├── REBUTTAL.md
├── REBUTTAL_SHORT.txt
└── REBUTTAL_STATE.json
```

## Workflow

### Step 1: Parse the reviews into claims, asks, and misunderstandings

For each reviewer comment, classify:
- factual misunderstanding
- presentation issue
- missing evidence
- missing experiment
- scope expansion request
- valid blocker

Write this into `RESPONSE_MATRIX.md`.

### Step 2: Decide what to accept

For every significant reviewer point, mark:
- `accept`
- `partial`
- `decline`

And record a reason.

Do not promise changes that the manuscript will not actually receive.

### Step 3: Draft the rebuttal

Structure:
1. brief opening
2. summary of global changes or clarifications
3. reviewer-by-reviewer responses

Each response should:
- restate the issue briefly
- answer concretely
- cite manuscript locations or planned edits when possible
- remain professional and non-defensive

### Step 4: Produce a short-form version

If a portal needs a plain-text limited response, write `REBUTTAL_SHORT.txt`.

### Step 5: Hand off to revision

At the end of `RESPONSE_MATRIX.md`, add:
- items already resolved by explanation only
- items requiring manuscript edits
- items intentionally declined

These become the input to `/paper-revise`.

## Key Rules

- Rebuttal is not a place for bluffing.
- Distinguish clarification-only issues from revision-required issues.
- If a reviewer request is mostly scope expansion, say so calmly and directly.
- Tie promises to actual planned edits.
- If the user wants the full closed loop, use `/paper-review-cycle-claude`.
