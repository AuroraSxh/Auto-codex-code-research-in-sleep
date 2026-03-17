---
name: auto-paper-improvement-loop-claude
description: "Autonomously improve a generated paper via Claude CLI review, Codex fixes, and recompilation for 2 rounds. Use when the user wants iterative paper polishing with Claude as the external reviewer, asks for a Claude paper battle, or wants the final paper-writing loop to use Claude instead of Codex self-review."
---

# Auto Paper Improvement Loop with Claude CLI

Autonomously improve the paper at: **$ARGUMENTS**

## Context

This skill is the Claude-backed variant of `/auto-paper-improvement-loop`.

Use it after the paper has already been generated and compiled. The loop is:
- Claude externally reviews the paper
- Codex edits the LaTeX source
- the paper is recompiled
- Claude re-reviews the revised paper

If the paper clears the improvement threshold and the user wants to move toward an actual submission lifecycle, hand off to `/paper-submission` or `/paper-review-cycle-claude`.

Unlike `/auto-review-loop-claude`, this skill is optimized for manuscript quality, narrative rigor, and paper structure rather than for running new research experiments.

## Constants

- **MAX_ROUNDS = 2** — Two rounds are usually enough for paper-level polishing
- **REVIEWER = local `claude` CLI**
- **REVIEW_LOG = `PAPER_IMPROVEMENT_LOG.md`**
- **STATE_FILE = `PAPER_IMPROVEMENT_STATE.json`**
- **POSITIVE_THRESHOLD = score >= 8/10, or verdict contains `ready`, `near-ready`, `accept`, or `sufficient`**

## Inputs

1. **Compiled paper** — `paper/main.pdf` or equivalent PDF
2. **LaTeX source files** — especially `main.tex` and `sections/*.tex`
3. **Optional prior improvement log** — if resuming

## Prerequisites

- Confirm Claude CLI exists with `command -v claude`
- Prefer non-interactive calls with `claude -p`
- Prefer `--effort max`
- Prefer `--model opus` when supported; if it fails, rerun without `--model`
- Save every raw Claude review to disk before summarizing it

## State persistence

Persist after each round:

```json
{
  "current_round": 1,
  "last_score": 7.5,
  "last_verdict": "not ready",
  "status": "in_progress",
  "timestamp": "2026-03-16T22:30:00"
}
```

Rules:
- overwrite `PAPER_IMPROVEMENT_STATE.json` after each round
- mark `status` as `completed` when the loop ends
- if the state is older than 24 hours and still marked in progress, treat it as stale unless the user explicitly asked to resume

## Workflow

### Step 0: Preserve the original PDF

```bash
cp paper/main.pdf paper/main_round0_original.pdf
```

### Step 1: Collect paper text

Concatenate the paper sections into a single review packet:

```bash
for f in paper/sections/*.tex; do
    echo "% === $(basename "$f") ==="
    cat "$f"
done > /tmp/paper_full_text.txt
```

If the paper does not use `paper/sections/`, gather the equivalent source files in the actual order used by `main.tex`.

### Step 2: Round 1 external review

Send the full paper text to Claude and save the raw output:

```bash
claude -p --model opus --effort max "$(cat <<'EOF'
You are reviewing a paper draft as an external senior reviewer.

Please provide:
1. Overall score out of 10
2. Summary
3. Strengths
4. Weaknesses ranked as CRITICAL / MAJOR / MINOR
5. For each CRITICAL or MAJOR weakness, a concrete fix
6. Missing references, if any
7. Verdict: ready / near-ready / not ready

Focus on:
- claims vs evidence alignment
- writing clarity
- self-containedness
- internal consistency
- limitations framing
- submission readiness

[insert full paper text]
EOF
)" > paper/round1_claude_review.md
```

If `--model opus` fails, rerun without `--model`.

### Step 3: Implement Round 1 fixes

Revise in Codex by priority:
1. CRITICAL issues
2. MAJOR issues
3. MINOR issues if they materially improve readability or polish

Typical fix classes:
- soften overclaims
- align abstract, introduction, discussion, and conclusion with the actual evidence
- remove repetition
- strengthen limitations
- improve notation consistency
- add missing interpretive bridges
- improve figure/table references and caption adequacy

### Step 4: Recompile after Round 1

```bash
cd paper && latexmk -C && latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
cp main.pdf main_round1.pdf
```

Verify compilation success before continuing.

### Step 5: Round 2 reassessment

For the second round, give Claude explicit continuity:
- previous score and verdict
- previous major concerns
- what was changed
- what was intentionally not changed and why

Prompt shape:

```text
You reviewed this paper previously.

Previous score: [X/10]
Previous verdict: [ready / near-ready / not ready]
Previous major concerns:
[list]

Changes since last round:
[list]

Comments intentionally not adopted:
[list with rationale]

Please reassess whether the revision materially addressed your prior concerns.
Return the same seven-part structure as before.
```

Save the raw response to `paper/round2_claude_review.md`.

### Step 6: Implement Round 2 fixes

Apply the remaining high-value changes. Do not bloat scope just to satisfy low-value stylistic comments.
If a central claim fails under review, recalibrate the narrative rather than polishing a broken story.

### Step 7: Recompile after Round 2

```bash
cd paper && latexmk -C && latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
cp main.pdf main_round2.pdf
```

### Step 8: Final format check

After the final recompilation:
- check page count
- check undefined references and citations
- inspect overfull hbox warnings
- fix any severe formatting issue before declaring completion

### Step 9: Document everything

Create or update `PAPER_IMPROVEMENT_LOG.md`:

```markdown
# Paper Improvement Log

## Score Progression

| Round | Score | Verdict | Key Changes |
|-------|-------|---------|-------------|
| Round 0 | X/10 | [verdict] | Baseline |
| Round 1 | Y/10 | [verdict] | [summary] |
| Round 2 | Z/10 | [verdict] | [summary] |

## Round 1 Review

<details>
<summary>Full Claude Review</summary>

[paste raw response verbatim]

</details>

## Round 2 Review

<details>
<summary>Full Claude Re-review</summary>

[paste raw response verbatim]

</details>
```

Also update `PAPER_IMPROVEMENT_STATE.json` after each round.

### Step 10: Submission handoff

If the final score is strong and the user wants next-step packaging:
- run `/paper-submission` for a real submission bundle
- or run `/paper-review-cycle-claude` for a full simulated review → rebuttal → revise cycle

## Key rules

- Use Claude for critique and Codex for revision
- Preserve all PDF checkpoints
- Save raw Claude responses verbatim
- Recompile after every meaningful revision round
- Do not invent results or references
- Prefer precise trimming and claim calibration over gratuitous content expansion
- Keep global consistency across abstract, introduction, discussion, conclusion, tables, and captions
- Do not treat a high score as the only gate; unresolved anonymity, citation, or package issues still block real submission

## Output

```text
paper/
├── main_round0_original.pdf
├── main_round1.pdf
├── main_round2.pdf
├── main.pdf
├── round1_claude_review.md
├── round2_claude_review.md
├── PAPER_IMPROVEMENT_LOG.md
└── PAPER_IMPROVEMENT_STATE.json
```
