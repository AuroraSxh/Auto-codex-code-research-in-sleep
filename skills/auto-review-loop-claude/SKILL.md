---
name: auto-review-loop-claude
description: Autonomous multi-round research review loop using Claude CLI as the external reviewer. Repeatedly sends the current research draft or manuscript to Claude, implements fixes in Codex, and re-reviews until the assessment is positive or max rounds are reached. Use when the user asks for an auto review loop with Claude, a Codex-to-Claude review battle, or repeated external review by Claude.
---

# Auto Review Loop with Claude CLI

Autonomously iterate: `Claude review -> Codex fixes -> Claude re-review`, until the external Claude assessment is positive or the loop reaches the configured round limit.

Treat this skill as an independent Claude-backed version of `auto-review-loop`, not as a Codex self-review pass.

This loop is for improving the work, not for gaming the reviewer. If a core claim breaks, pivot the narrative or scope instead of hiding the weakness.

## Context: $ARGUMENTS

## Constants

- MAX_ROUNDS = 4
- POSITIVE_THRESHOLD = score >= 8/10, or verdict contains `ready`, `near-ready`, `accept`, or `sufficient`
- REVIEW_DOC = `AUTO_REVIEW.md`
- REVIEW_STATE = `REVIEW_STATE.json`
- REVIEWER = local `claude` CLI

## Prerequisites

- Confirm Claude CLI exists with `command -v claude`.
- Prefer non-interactive calls with `claude -p` or `claude --print`.
- Prefer `--effort max` for substantive rounds.
- Prefer `--model opus` when supported; if that fails, rerun without `--model`.
- Save every raw Claude response before summarizing it.

## State persistence

Persist loop state after every round so long runs can resume cleanly:

```json
{
  "round": 2,
  "status": "in_progress",
  "last_score": 7.5,
  "last_verdict": "not ready",
  "pending_items": [
    "rewrite discussion",
    "tighten claims about generalizability"
  ],
  "timestamp": "2026-03-16T22:00:00"
}
```

Rules:
- overwrite `REVIEW_STATE.json` after each round
- set `"status": "completed"` when the loop ends
- if a stale in-progress state is older than 24 hours, treat it as abandoned and start fresh unless the user asked to resume it

## Workflow

### Initialization

1. Check for `REVIEW_STATE.json`.
2. If there is a recent in-progress state, read it together with `AUTO_REVIEW.md` and resume from the next round.
3. Read the current manuscript, report, rebuttal, or project summary.
4. Read any prior Claude review logs if this is not Round 1.
5. Create or update `AUTO_REVIEW.md` with a header and current timestamp.

### Phase A: Build the review packet

Prepare a self-contained packet for Claude that includes:
- the current round number
- the review standard or target venue
- the full manuscript or the revised sections
- prior round score and verdict, if any
- a short summary of what changed since the last round
- explicit questions about readiness, remaining blockers, and minimum fixes

Do not assume Claude has any memory of earlier rounds unless you include that context in the prompt.

### Phase B: Ask Claude for the review

Use a non-interactive CLI call and write the raw output to a round file.

Preferred pattern:

```bash
claude -p --model opus --effort max "$(cat <<'EOF'
[self-contained prompt]
EOF
)" > round1_claude_review.md
```

If `--model opus` fails, rerun without `--model`.

Ask for this structure:
1. Overall assessment
2. Score out of 10
3. Major concerns ranked by severity
4. Minor concerns
5. Minimum revision package
6. Verdict: ready / near-ready / not ready

### Phase C: Parse the assessment

Extract:
- numeric score
- verdict string
- ranked action items
- explicitly resolved concerns from prior rounds, if applicable

Stop the loop early if the score or verdict meets `POSITIVE_THRESHOLD`.

### Phase D: Implement fixes in Codex

If the manuscript is not yet ready:
- revise the draft locally in Codex
- accept, reject, or partially accept each major Claude comment
- if the user asked for a battle, document why rejected comments were not adopted
- prefer high-impact changes first: unsupported claims, structural weaknesses, repeated arguments, missing evidence framing, overstatement
- fix before re-review; do not immediately ask for another round on the same unresolved draft unless the user explicitly wants a second opinion

Do not let Claude silently rewrite the manuscript. Claude critiques; Codex edits.

### Phase E: Re-review with continuity

For later rounds, send Claude:
- the previous score
- the prior major concerns
- what changed in response
- what was intentionally not changed and why
- the updated manuscript or updated sections

Ask Claude to judge whether the revisions materially fixed the previous concerns instead of restarting from zero.

Useful follow-up prompts:
- `Did the revision materially fix the previous major concerns?`
- `Which remaining issue is most likely to block acceptance?`
- `What is the smallest next edit package that would move this manuscript forward?`
- `Which of your previous concerns are now resolved?`

### Phase F: Document the round

Append to `AUTO_REVIEW.md`:

```markdown
## Round N

### Assessment Summary
- Score: X/10
- Verdict: [ready / near-ready / not ready]
- Main blockers: [list]

### Reviewer Raw Response

<details>
<summary>Full Claude response</summary>

[paste the complete raw review here]

</details>

### Actions Taken
- [implemented changes]

### Battle Notes
- [accepted comments]
- [rejected comments and rationale]

### Status
- [continue / stop]
```

Also update `REVIEW_STATE.json` with the latest round state.

### Termination

When the loop ends:
- mark `REVIEW_STATE.json` as completed
- append a final summary to `AUTO_REVIEW.md`
- record the score trajectory
- list remaining blockers if the loop stopped without reaching readiness
- state clearly whether the next step should be manual revision, scope reduction, or submission preparation

## Prompt template

Use a prompt like this for Round 1:

```text
You are acting as an external senior reviewer for this research manuscript.

Round: 1 of 4
Review standard: [target journal / conference / academic review article]

Please provide:
1. Overall assessment
2. Score out of 10
3. Major concerns ranked by severity
4. Minor concerns
5. The minimum revision package that would most improve the manuscript
6. A verdict: ready, near-ready, or not ready

Important constraints:
- Be concrete and critical.
- Distinguish unsupported claims from merely stylistic weaknesses.
- If a criticism is mainly scope expansion rather than necessity, say so.
- Do not request unrealistic new work unless it is essential.

Context:
[project summary and target]

Manuscript:
[full manuscript or key sections]
```

Use a prompt like this for Round 2+:

```text
You reviewed this manuscript previously.

Previous score: [X/10]
Previous verdict: [ready / near-ready / not ready]
Previous major concerns:
[list]

Changes since last round:
[list]

Comments intentionally not adopted:
[list with rationale]

Please reassess whether the revision materially addressed your prior concerns.
Return the same six-part structure as before.
```

## Key rules

- Use Claude for critique and Codex for revision.
- Keep each review prompt self-contained.
- Save raw round outputs before summarizing them.
- Preserve accepted versus rejected reviewer comments when the loop is adversarial or battle-style.
- Prefer full-manuscript review in Round 1 and targeted reassessment in later rounds.
- If Claude CLI is missing or unauthenticated, state that clearly and stop rather than silently switching reviewers.
