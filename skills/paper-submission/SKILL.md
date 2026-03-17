---
name: paper-submission
description: Prepare a real paper submission package from a finished manuscript. Use when the user says "submit paper", "prepare submission", "投稿", "submission package", "camera ready", "final checks", or wants a manuscript turned into a venue-ready bundle with checklists, metadata, and packaging.
---

# Paper Submission Package

Prepare a concrete submission bundle for: **$ARGUMENTS**

This skill is for the stage after the manuscript is already written. It converts a paper draft into an auditable submission package rather than merely declaring the paper "submission-ready".

## Inputs

1. `paper/` or equivalent manuscript directory
2. Target venue or journal, if known
3. Any explicit constraints:
   - anonymity / double blind
   - page limit
   - rebuttal or revision history
   - camera-ready vs initial submission

## Output Files

Create a `submission/` directory when the task is substantial:

```text
submission/
├── SUBMISSION_CHECKLIST.md
├── SUBMISSION_PACKAGE.md
├── submission_manifest.json
├── abstract.txt
├── keywords.txt
├── title.txt
├── cover_letter.md            # for journal-style submission when relevant
├── source_bundle_manifest.md
└── final_notes.md
```

If the paper is not in a `paper/` directory, keep the same structure in a sibling `submission/` folder near the manuscript.

## Workflow

### Step 1: Read the actual submission target

Identify:
- venue or journal
- review model: conference, journal, workshop, rebuttal-based, rolling
- page limit and appendix policy
- anonymization policy
- artifact or supplemental expectations

If the venue is not given, infer the likely target from the manuscript style, but say that this is an inference.

### Step 2: Verify the manuscript package

Check:
- the compiled PDF exists
- title, abstract, keywords, author block, and bibliography are present
- references resolve
- page count is within limits
- acknowledgements, funding, or identity leaks are appropriate for the submission mode
- appendices, supplement, or code availability statements are consistent

Do not assume "compiled successfully" means "ready to submit".

### Step 3: Run the submission gate

Create `SUBMISSION_CHECKLIST.md` with concrete pass/fail items:
- PDF compiles and opens
- page limit passes
- anonymity passes or is explicitly not required
- figures/tables/citations resolve
- references are real and cited
- title/abstract/keywords are final
- response to known reviewer-facing risks is reflected in the paper
- supplemental files are present if promised

Mark each item:
- `PASS`
- `WARN`
- `FAIL`

### Step 4: Prepare the metadata bundle

Write:
- `title.txt`
- `abstract.txt`
- `keywords.txt`

If the user needs a journal-style package, also write:
- `cover_letter.md`

The cover letter should be factual, brief, and aligned with the actual paper. Do not oversell.

### Step 5: Prepare the submission manifest

Write `submission_manifest.json` with fields like:

```json
{
  "target": "ICLR 2027",
  "submission_type": "initial",
  "anonymity": "double_blind",
  "main_pdf": "paper/main.pdf",
  "supplement": [],
  "source_dir": "paper/",
  "page_check": "pass",
  "reference_check": "pass",
  "open_issues": []
}
```

### Step 6: Call out blockers honestly

If anything would reasonably block submission, record it in both:
- `SUBMISSION_CHECKLIST.md`
- `SUBMISSION_PACKAGE.md`

Do not hide weaknesses to force a "ready" label.

## Key Rules

- A paper is not ready merely because it scores well in review.
- Prefer explicit pass/fail checks over vague reassurance.
- Treat anonymity, page limits, unresolved citations, and promised-but-missing supplements as real blockers.
- If the manuscript still needs substantive changes, direct the user to `/paper-revise` rather than pretending the package is ready.
- If the user wants simulated peer review before submission, direct to `/peer-review-claude` or `/paper-review-cycle-claude`.
