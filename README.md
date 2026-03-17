# Auto Codex Code Research in Sleep

> This repository is adapted from [Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep). The current Codex-oriented skills and workflow descriptions were modified in Codex rather than maintained upstream, so treat them as a downstream adaptation: review prompts, defaults, model/provider assumptions, and environment requirements carefully before using them in real runs.

Codex-first research skills for running idea discovery, experiment loops, paper writing, reviewer simulation, rebuttal, revision, and submission packaging with minimal manual orchestration.

This repository follows the ARIS workflow shape, but adapts it for a Codex workspace:
- Codex is the main executor and editor.
- Claude CLI is used where the skill explicitly calls for external review.
- MiniMax is supported as an optional alternate review path.
- Project environment notes can still live in `CLAUDE.md`, but the skills are written to work as Codex-compatible ports rather than strict Claude-only artifacts.

## What This Repo Contains

The repository currently ships `26` skills under [skills/](skills):

### Research Discovery
- `research-lit`
- `novelty-check`
- `idea-creator`
- `idea-discovery`
- `idea-discovery-robot`

### Experiment Execution and Iteration
- `run-experiment`
- `monitor-experiment`
- `analyze-results`
- `auto-review-loop-claude`
- `auto-review-loop-minimax`
- `research-review-claude`
- `research-pipeline`

### Paper Writing
- `paper-plan`
- `paper-figure`
- `paper-write`
- `paper-compile`
- `paper-writing`
- `auto-paper-improvement-loop-claude`

### Submission and Review Lifecycle
- `paper-submission`
- `peer-review-claude`
- `paper-rebuttal`
- `paper-revise`
- `paper-review-cycle-claude`

### Utilities and Extensions
- `feishu-notify`
- `dse-loop`
- `pixel-art`

## Why This Fork Exists

ARIS already defines a strong autonomous research loop. This Codex fork keeps that structure, but makes two changes:

1. It ports the original Claude-oriented skill text into a Codex-friendly form.
2. It keeps the later-stage paper lifecycle as first-class workflow pieces instead of stopping at "the draft looks good".

In practice, this means the repository is useful for both:
- end-to-end research iteration
- post-draft submission, review, rebuttal, and revision handling

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/AuroraSxh/Auto-codex-code-research-in-sleep.git

# 2. Install the skills into Codex
mkdir -p ~/.codex/skills
cp -R Auto-codex-code-research-in-sleep/skills/* ~/.codex/skills/

# 3. Optional: install reviewer/runtime dependencies
brew install tmux
python3 -m pip install --user seaborn
npm install -g @anthropic-ai/claude-code

# 4. Start using the skills from Codex
```

Typical entry points:

```text
/idea-discovery "your research direction"
/research-pipeline "your research direction"
/paper-writing "NARRATIVE_REPORT.md"
/paper-review-cycle-claude "paper/"
```

## Prerequisites

Different skills require different local capabilities.

### Core
- Codex with local skill loading
- `python3`
- `git`
- `rg`

### For Claude-backed review skills
- local `claude` CLI
- authenticated Claude session

Skills affected:
- `research-review-claude`
- `auto-review-loop-claude`
- `peer-review-claude`
- `paper-review-cycle-claude`
- `auto-paper-improvement-loop-claude`

### For experiment deployment skills
- local or remote Python environment
- `ssh`, `rsync`, `screen` or `tmux`
- optional GPU access

Skills affected:
- `run-experiment`
- `monitor-experiment`
- `research-pipeline`
- `idea-discovery`
- `idea-creator`

### For LaTeX compilation skills
- `latexmk`
- `pdflatex`
- `bibtex`
- `pdftotext`

Skills affected:
- `paper-compile`
- `paper-writing`
- `auto-paper-improvement-loop-claude`

### Optional integrations
- `~/.codex/feishu.json` or `~/.claude/feishu.json` for Feishu/Lark
- Zotero / Obsidian MCP-style integrations if your environment exposes them
- `MINIMAX_API_KEY` or config-backed equivalent for `auto-review-loop-minimax`

## Main Workflows

### Workflow 1: Literature to Executable Idea

Use this when you do not yet have a concrete project.

```text
/research-lit
  -> /idea-creator
  -> /novelty-check
  -> /research-review-claude
```

One-command wrapper:

```text
/idea-discovery "direction"
```

Robotics-specific variant:

```text
/idea-discovery-robot "direction"
```

Output:
- `IDEA_REPORT.md`
- novelty and reviewer framing
- pilot recommendations

### Workflow 2: Experiment Loop While You Sleep

Use this when you already have a hypothesis or draft direction and want autonomous iteration.

```text
implement
  -> /run-experiment
  -> /monitor-experiment
  -> /analyze-results
  -> /auto-review-loop-claude
```

MiniMax variant:

```text
/auto-review-loop-minimax "topic-or-scope"
```

Typical behavior:
- reviewer identifies weaknesses
- Codex edits code or framing
- experiments are rerun
- results are collected and reassessed
- loop stops at threshold or round cap

### Workflow 3: Narrative Report to Paper

Use this when you already have results and want a manuscript.

```text
/paper-plan
  -> /paper-figure
  -> /paper-write
  -> /paper-compile
  -> /auto-paper-improvement-loop-claude
```

One-command wrapper:

```text
/paper-writing "NARRATIVE_REPORT.md"
```

Outputs:
- `paper/main.tex`
- section files
- figures and tables
- compiled PDF
- improvement logs

### Workflow 4: Submission to Re-review Cycle

Use this when the draft already exists and you want realistic post-draft handling.

```text
/paper-submission
  -> /peer-review-claude
  -> /paper-rebuttal
  -> /paper-revise
  -> /peer-review-claude
```

One-command wrapper:

```text
/paper-review-cycle-claude "paper/"
```

Outputs:
- submission package
- reviewer reports
- rebuttal artifacts
- revision logs
- second-round review

## Skill Selection Guide

Use these shortcuts when you are not sure which skill to call:

| Goal | Recommended Skill |
|------|-------------------|
| Find papers and map a field | `research-lit` |
| Check whether an idea is new | `novelty-check` |
| Generate ranked ideas | `idea-creator` |
| Run the whole idea-discovery loop | `idea-discovery` |
| Run the robotics-specific variant | `idea-discovery-robot` |
| Launch experiments | `run-experiment` |
| Monitor remote jobs | `monitor-experiment` |
| Summarize experiment outputs | `analyze-results` |
| Run a multi-round external review loop | `auto-review-loop-claude` |
| Use MiniMax instead of Claude for the loop | `auto-review-loop-minimax` |
| Build a paper from a report | `paper-writing` |
| Compile and fix a paper PDF | `paper-compile` |
| Simulate conference-style review | `peer-review-claude` |
| Write a rebuttal | `paper-rebuttal` |
| Apply review-driven manuscript edits | `paper-revise` |
| Package a real submission bundle | `paper-submission` |
| Run the full post-draft review lifecycle | `paper-review-cycle-claude` |

## Design Principles

This repository follows a few rules consistently:

- external critique is more useful than self-congratulation
- fix before re-review
- preserve raw reviewer artifacts
- keep experiment evidence tied to claims
- separate manuscript quality from submission readiness
- keep rebuttal commitments traceable into actual revisions

Those rules matter because autonomous research workflows usually fail in the same ways:
- they polish a broken story
- they rerun review without fixing the underlying issue
- they treat a good draft as if it were already a submission package
- they lose the mapping from reviewer request to manuscript change

## Important Caveats

- This is a downstream Codex adaptation, not the upstream ARIS source of truth.
- Some skills preserve ARIS-era assumptions such as `CLAUDE.md`, Claude CLI availability, or MCP-style integrations, but they were rewritten to behave as Codex-compatible ports.
- Tooling requirements are real. A skill may load correctly but still need LaTeX, a remote server, a reviewer CLI, or an API key to complete its full workflow.
- Human review is still required. These skills can accelerate execution, but they do not remove the need for domain judgment.

## Repository Layout

```text
skills/
├── analyze-results/
├── auto-paper-improvement-loop-claude/
├── auto-review-loop-claude/
├── auto-review-loop-minimax/
├── dse-loop/
├── feishu-notify/
├── idea-creator/
├── idea-discovery/
├── idea-discovery-robot/
├── monitor-experiment/
├── novelty-check/
├── paper-compile/
├── paper-figure/
├── paper-plan/
├── paper-rebuttal/
├── paper-review-cycle-claude/
├── paper-revise/
├── paper-submission/
├── paper-write/
├── paper-writing/
├── peer-review-claude/
├── pixel-art/
├── research-lit/
├── research-pipeline/
├── research-review-claude/
└── run-experiment/
```

## Suggested Usage Patterns

### Pattern A: Idea to paper draft

```text
/idea-discovery "direction"
  -> implement
  -> /run-experiment
  -> /auto-review-loop-claude
  -> /paper-writing "NARRATIVE_REPORT.md"
```

### Pattern B: Draft to realistic submission rehearsal

```text
/paper-writing "NARRATIVE_REPORT.md"
  -> /paper-review-cycle-claude "paper/"
```

### Pattern C: Existing real reviews to revised manuscript

```text
/paper-rebuttal
  -> /paper-revise
```

### Pattern D: Lightweight reviewer pressure before actual submission

```text
/peer-review-claude
  -> /paper-revise
  -> /peer-review-claude
```

## Credits

- Original workflow inspiration and source repository: [Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)
- This repository keeps the upstream research automation spirit, but adapts the skills for a Codex-centered workspace and extends the post-draft paper lifecycle.
