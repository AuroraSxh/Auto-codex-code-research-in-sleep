---
name: monitor-experiment
description: Monitor running experiments, check progress, collect results. Use when user says "check results", "is it done", "monitor", or wants experiment output.
argument-hint: [server-alias or screen-name]
---

## Codex Port Note

This skill was originally authored for Claude-oriented workflows and has been adapted for Codex while preserving the original workflow shape and deliverables.

- Treat `mcp__codex__codex` and `mcp__codex__codex-reply` as direct Codex review passes. If your Codex interface exposes review differently, run an equivalent high-effort Codex reasoning pass and persist the raw output the same way the skill expects.
- Treat `Agent` and `Skill` references as invoking the corresponding local Codex skills or continuing the named sub-workflow manually when no direct skill dispatcher exists.
- Treat `WebSearch` and `WebFetch` references as Codex web browsing/search.
- Prefer Codex-native config paths such as `~/.codex/...`; if the skill mentions `~/.claude/...`, use it as a compatibility fallback rather than a requirement.
- Treat `CLAUDE.md` as the project environment/runbook file. Reuse it if present, or mirror the same information into whatever project note the current Codex workflow uses.

# Monitor Experiment Results

Monitor: $ARGUMENTS

## Workflow

### Step 1: Check What's Running
```bash
ssh <server> "screen -ls"
```

### Step 2: Collect Output from Each Screen
For each screen session, capture the last N lines:
```bash
ssh <server> "screen -S <name> -X hardcopy /tmp/screen_<name>.txt && tail -50 /tmp/screen_<name>.txt"
```

If hardcopy fails, check for log files or tee output.

### Step 3: Check for JSON Result Files
```bash
ssh <server> "ls -lt <results_dir>/*.json 2>/dev/null | head -20"
```

If JSON results exist, fetch and parse them:
```bash
ssh <server> "cat <results_dir>/<latest>.json"
```

### Step 4: Summarize Results

Present results in a comparison table:
```
| Experiment | Metric | Delta vs Baseline | Status |
|-----------|--------|-------------------|--------|
| Baseline  | X.XX   | —                 | done   |
| Method A  | X.XX   | +Y.Y              | done   |
```

### Step 5: Interpret
- Compare against known baselines
- Flag unexpected results (negative delta, NaN, divergence)
- Suggest next steps based on findings

### Step 6: Feishu Notification (if configured)

After results are collected, check `~/.codex/feishu.json` first and fall back to `~/.claude/feishu.json`:
- Send `experiment_done` notification: results summary table, delta vs baseline
- If config absent or mode `"off"`: skip entirely (no-op)

## Key Rules
- Always show raw numbers before interpretation
- Compare against the correct baseline (same config)
- Note if experiments are still running (check progress bars, iteration counts)
- If results look wrong, check training logs for errors before concluding
