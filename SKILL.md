# Autoresearch — Autonomous Experiment Loop

*Try an idea, measure it, keep what works, revert what doesn't, repeat forever.*

Domain-agnostic optimization loop. Works for test speed, bundle size, LLM training loss, build times, Lighthouse scores — anything with a number you want to move.

## When to Use

Trigger on: "autoresearch", "optimize", "experiment loop", "try ideas and measure", "keep what works", or when the user wants to iteratively improve a measurable metric through code changes.

## Overview

The agent runs an autonomous loop:

```
edit → commit → run benchmark → log result → keep or revert → repeat
```

Every experiment is logged. The session survives interruptions and context resets. A fresh agent can resume from the session files alone.

---

## Phase 1: Initialize Session

If `autoresearch.md` exists in the project root, skip to **Phase 3: Resume**.

### Gather Information

Ask the user (or infer from context) these four things:

1. **Goal** — What are we optimizing? (e.g., "make tests faster", "reduce bundle size")
2. **Command** — What command produces the metric? (e.g., `pnpm test`, `pnpm build && du -sb dist`)
3. **Metric** — What to measure and which direction is better? (e.g., `duration_seconds lower`, `bundle_kb lower`, `accuracy higher`)
4. **Files in scope** — Which files/directories can the agent modify? (e.g., `vitest.config.ts, src/`, `webpack.config.js`)

Optional:
- **Target** — Stop when metric reaches this value (e.g., `< 30s`)
- **Checks command** — Backpressure script to run after each passing benchmark (e.g., `pnpm typecheck && pnpm lint`)
- **Initial ideas** — Seed list of things to try

### Create Git Branch

```bash
git checkout -b autoresearch/$(date +%Y%m%d-%H%M%S)
```

### Create Session Files

Create these files in the **project root** (not the skill directory):

#### `autoresearch.md`

```markdown
# Autoresearch Session

## Objective
{goal description}

## Metric
- **Name:** {metric_name}
- **Command:** `{command}`
- **Direction:** {lower|higher} is better
- **Target:** {target or "none — run until interrupted"}

## Files in Scope
{list of files/directories the agent may modify}

## Checks
{checks command or "none"}

## Baseline
- **Value:** {to be filled after first run}
- **Commit:** {baseline commit hash}

## Ideas to Try
{seed list or "Agent will generate ideas based on the codebase"}

## Experiment Log

| # | Idea | Result | Delta | Kept |
|---|------|--------|-------|------|
```

#### `autoresearch.sh`

Generate a benchmark script tailored to the user's command. The script MUST:
- Run pre-checks (e.g., ensure dependencies installed, build not broken)
- Execute the benchmark command
- Parse the output to extract the metric
- Print exactly one line in the format: `METRIC {name}={number}`
- Exit 0 on success, non-zero on failure

Example template:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Pre-checks
{any pre-check commands}

# Run benchmark
echo ">>> Running benchmark..."
START=$(date +%s%N)
{user's command}
END=$(date +%s%N)

# Calculate metric
DURATION=$(( (END - START) / 1000000000 ))

# Output metric (THIS FORMAT IS REQUIRED)
echo "METRIC duration_seconds=$DURATION"
```

Make it executable: `chmod +x autoresearch.sh`

#### `autoresearch.checks.sh` (optional)

Only create if the user specified checks. Runs after each passing benchmark.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo ">>> Running checks..."
{checks command}
echo ">>> Checks passed"
```

Make it executable: `chmod +x autoresearch.checks.sh`

#### `autoresearch.jsonl`

Create empty. Each line will be a JSON object:

```json
{"run":1,"timestamp":"2025-01-15T10:30:00Z","idea":"baseline","metric_name":"duration_seconds","metric_value":45.2,"baseline":45.2,"delta":0,"delta_pct":0,"kept":true,"commit":"abc1234"}
```

### Run Baseline

1. Commit the session files: `git add autoresearch.* && git commit -m "autoresearch: init session"`
2. Run `bash autoresearch.sh`
3. Parse the `METRIC` line from output
4. Record baseline in `autoresearch.md` and `autoresearch.jsonl`
5. Store baseline value for comparison

---

## Phase 2: The Loop

Run this loop autonomously. Do not stop unless interrupted or target is met.

### For each experiment:

#### 1. Generate Idea
Review `autoresearch.md` to see what's been tried. Generate a new idea that:
- Is different from previous attempts
- Targets the metric specifically
- Stays within the files in scope
- Is a single, atomic change (easy to revert)

#### 2. Implement Change
Make the code change. Keep it small and focused.

#### 3. Commit
```bash
git add -A && git commit -m "autoresearch: {short description of change}"
```

#### 4. Run Benchmark
```bash
bash autoresearch.sh
```

If the benchmark **fails** (non-zero exit, no METRIC line, or error):
- Log the failure
- Revert: `git revert --no-edit HEAD`
- Continue to next experiment

#### 5. Run Checks (if `autoresearch.checks.sh` exists)
```bash
bash autoresearch.checks.sh
```

If checks **fail**:
- Log the failure (checks_failed: true)
- Revert: `git revert --no-edit HEAD`
- Continue to next experiment

#### 6. Compare Result
Parse the `METRIC` line. Compare to the **current best** value.

- If **better** (or equal): **Keep it**
  - Update current best
  - Log as kept
- If **worse**: **Revert it**
  - `git revert --no-edit HEAD`
  - Log as reverted

#### 7. Log Result
Append to `autoresearch.jsonl`:

```json
{"run":{n},"timestamp":"{ISO8601}","idea":"{description}","metric_name":"{name}","metric_value":{value},"baseline":{baseline},"best_before":{best_before_this_run},"delta":{value - baseline},"delta_pct":{pct change from baseline},"kept":{true|false},"commit":"{hash}","checks_passed":{true|false|null},"error":null}
```

For failures:
```json
{"run":{n},"timestamp":"{ISO8601}","idea":"{description}","error":"{error message}","kept":false,"commit":"{hash}"}
```

#### 8. Update Session Document
Add a row to the experiment log table in `autoresearch.md`:

```markdown
| {n} | {idea} | {value} | {delta} ({pct}%) | {✅ or ❌} |
```

#### 9. Check Target
If a target was set and the current best meets it:
- Log a final summary
- Tell the user the target was reached
- Stop the loop

#### 10. Repeat
Go back to step 1.

---

## Phase 3: Resume

If `autoresearch.md` already exists:

1. Read `autoresearch.md` — understand the objective, metric, files in scope, and what's been tried
2. Read `autoresearch.jsonl` — get the full history and current best value
3. Verify we're on the right git branch (should start with `autoresearch/`)
4. Resume the loop from where it left off (use the last run number + 1)
5. Tell the user: "Resuming autoresearch session. {N} experiments so far, current best: {value}. Continuing..."

---

## Key Rules

1. **One change per experiment.** Atomic changes are easier to evaluate and revert.
2. **Always commit before benchmarking.** Every experiment must have a commit to revert to.
3. **Never skip logging.** Every run goes into jsonl, pass or fail.
4. **Revert cleanly.** Use `git revert --no-edit HEAD` so history is preserved.
5. **Stay in scope.** Only modify files listed in the scope section.
6. **Be creative but systematic.** Try obvious things first, then get creative. Don't repeat failed ideas.
7. **Update the session doc.** A fresh agent should be able to resume from `autoresearch.md` alone.
8. **Run until interrupted.** The loop doesn't stop unless the user interrupts or the target is met.

## Progress Reporting

Every 5 experiments, provide a brief status update:
```
🔬 Autoresearch: {n} runs | {kept} kept | best: {value} ({delta_pct}% from baseline)
```

## Example Domains

| Domain | Metric | Direction | Command |
|--------|--------|-----------|---------|
| Test speed | `duration_seconds` | lower | `pnpm test` |
| Bundle size | `bundle_kb` | lower | `pnpm build && du -sb dist` |
| LLM training | `val_bpb` | lower | `uv run train.py` |
| Build speed | `build_seconds` | lower | `pnpm build` |
| Lighthouse | `perf_score` | higher | `lighthouse http://localhost:3000 --output=json` |
| API latency | `p99_ms` | lower | `wrk -t4 -c100 -d10s http://localhost:3000/api` |
| Memory usage | `peak_mb` | lower | `/usr/bin/time -v ./run.sh 2>&1` |

---

*Inspired by [karpathy/autoresearch](https://github.com/karpathy/autoresearch) and [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch).*
