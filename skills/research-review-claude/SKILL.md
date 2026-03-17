---
name: research-review-claude
description: Use Claude CLI as an external reviewer for research ideas, paper drafts, rebuttals, experiment summaries, or review loops when the user wants Codex to write or revise the work but wants the critique to come from Claude rather than Codex. Trigger when the user asks for Claude review, external review by Claude, Codex-to-Claude review, or a multi-round review battle. If the user specifically wants reviewer-style reports, meta-review, or a submission simulation, prefer `peer-review-claude`.
---

# Research Review with Claude CLI

Use Claude as an external reviewer after Codex has written, revised, or assembled the research material.

Treat this skill as a `Codex author -> Claude reviewer -> Codex rebuttal/revision` workflow, not as a Codex self-review workflow.

If the request is explicitly about formal paper review, rebuttal, or post-review revision cycles, route to:
- `/peer-review-claude` for reviewer-style reports
- `/paper-rebuttal` for author responses
- `/paper-revise` for implementing review-driven manuscript changes
- `/paper-review-cycle-claude` for the full closed loop

## Prerequisites

- Confirm that the local `claude` CLI is installed with `command -v claude`.
- Prefer non-interactive review calls with `claude -p` or `claude --print`.
- Prefer `--effort max` for substantive reviews.
- Prefer `--model opus` when available. If model selection is unavailable or fails, omit `--model` and continue with the default Claude model.

## Workflow

### Step 1: Assemble the review packet

Read only the material Claude actually needs:
- paper draft, report, outline, rebuttal, or experiment summary
- any prior review log if this is not Round 1
- a short note on the target venue, audience, or review standard

Before calling Claude, summarize for yourself:
- the core claim
- the intended contribution
- the strongest evidence
- the known weaknesses
- the specific feedback you want from Claude

Keep the review packet self-contained. Do not assume Claude has your local context unless you include it in the prompt.

### Step 2: Ask Claude for an external review

Use a non-interactive CLI call and save the raw output to disk.

Preferred pattern:

```bash
claude -p --model opus --effort max "$(cat <<'EOF'
[self-contained review prompt here]
EOF
)" > round1_claude_review.md
```

If `--model opus` is not accepted, rerun without `--model`.

Ask for concrete deliverables, not vague commentary. Preferred outputs:
- overall score out of 10
- publication readiness or decision tendency
- major concerns ranked by severity
- minor concerns
- missing experiments or evidence
- specific rewrite advice
- short recommendation on what would most improve the paper

### Step 3: Force the review format

Ask Claude to return a stable structure so later rounds are easier to compare.

Preferred section order:
1. Overall assessment
2. Score
3. Major concerns
4. Minor concerns
5. Actionable revision plan
6. Verdict after revision threshold

For stronger consistency, tell Claude to be explicit about:
- which claims are unsupported
- which sections are too weak, repetitive, or overstated
- what the minimum acceptable fix would be

### Step 4: Revise in Codex, not in Claude

After receiving the review:
- decide which comments to accept
- explicitly rebut or decline comments you disagree with
- revise the local manuscript in Codex
- record the rationale for disagreements when the user asked for a review battle

Do not let Claude silently control the manuscript. Codex remains the author/editor.

### Step 5: Run later rounds with continuity

For Round 2 and later, include:
- the prior round score
- the key criticisms from the last round
- what changed in response
- what you intentionally did not change and why
- the updated manuscript or updated sections

Ask Claude to evaluate whether the revision actually addressed the prior concerns instead of re-reviewing from scratch.

Useful follow-up prompts:
- "Did the revision materially fix the previous major concerns?"
- "Which remaining issue is still most likely to block acceptance?"
- "What is the smallest next edit package that would move this from X/10 to Y/10?"
- "Which of your prior comments do you now consider resolved?"

### Step 6: Stop at a real convergence point

Stop the loop when one of these is true:
- the target score or readiness threshold is reached
- the remaining issues are low-value or stylistic
- further revision would expand scope beyond the user's goal
- Claude begins repeating concerns without materially new signal

## Output and logging

Always save the review trail in a dedicated folder when the task is substantial.

Recommended files:
- `round1_claude_review.md`
- `round2_claude_review.md`
- `round3_claude_review.md`
- `AUTO_REVIEW.md` or `REVIEW_LOG.md`
- `REVIEW_STATE.json` if the loop needs resumability

The summary log should capture:
- score trajectory by round
- accepted comments
- rejected comments and rationale
- key manuscript changes
- current blocker, if any

## Prompt template

Use a prompt of this shape and adapt it to the domain:

```text
You are acting as an external senior reviewer for this research manuscript.

Review standard: [target journal / conference / academic review article]
Goal of this round: [initial review / reassessment after revision / battle round]

Please provide:
1. Overall assessment
2. Score out of 10
3. Major concerns, ranked by severity
4. Minor concerns
5. The minimum revision package that would most improve the manuscript
6. A brief verdict on whether the manuscript is ready, near-ready, or not ready

Important constraints:
- Be concrete and critical.
- Distinguish unsupported claims from merely improvable phrasing.
- If a criticism is based on scope expansion rather than necessity, say so.
- Do not ask for unrealistic new work unless it is truly essential.

Context:
[insert concise project context]

Manuscript:
[insert manuscript text or the relevant sections]
```

## Key rules

- Use Claude for the critique and Codex for the revision.
- Save raw Claude outputs before summarizing them.
- Keep the review prompt self-contained.
- Prefer full-manuscript review for Round 1 and targeted reassessment for later rounds.
- When the user asks for a "battle", explicitly preserve accepted versus rejected reviewer comments.
- If `claude` CLI is unavailable or unauthenticated, state that clearly and fall back to a different review path only if the user approves or the task requires continuation.
