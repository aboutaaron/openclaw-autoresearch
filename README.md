# autoresearch — autonomous experiment loop for OpenClaw

**[Install](#install)** · **[Usage](#usage)** · **[How it works](#how-it-works)**

*Try an idea, measure it, keep what works, revert what doesn't, repeat forever.*

An [OpenClaw](https://openclaw.com) skill that runs autonomous optimization loops. Tell the agent what to optimize, and it will iteratively make changes, benchmark them, keep improvements, and revert regressions — indefinitely.

Inspired by [karpathy/autoresearch](https://github.com/karpathy/autoresearch) and ported from [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch).

---

## What It Does

The agent runs a loop:

```
edit → commit → benchmark → keep or revert → repeat
```

Every experiment is logged to `autoresearch.jsonl`. The session document (`autoresearch.md`) captures full context so any agent — or a fresh context window — can resume where it left off.

Domain-agnostic. Works for anything with a measurable metric.

## Example Domains

| Domain | Metric | Command |
|--------|--------|---------|
| Test speed | seconds ↓ | `pnpm test` |
| Bundle size | KB ↓ | `pnpm build && du -sb dist` |
| LLM training | val_bpb ↓ | `uv run train.py` |
| Build speed | seconds ↓ | `pnpm build` |
| Lighthouse | perf score ↑ | `lighthouse http://localhost:3000 --output=json` |
| API latency | p99 ms ↓ | `wrk -t4 -c100 -d10s http://localhost:3000/api` |

---

## Install

Copy the skill to your OpenClaw workspace:

```bash
cp -r autoresearch ~/.openclaw/workspace/skills/
```

Or clone and symlink:

```bash
git clone https://github.com/YOUR_USER/autoresearch.git
ln -s $(pwd)/autoresearch ~/.openclaw/workspace/skills/autoresearch
```

The skill is available immediately — no restart needed.

---

## Usage

### Start a session

Tell the agent to run autoresearch:

> "Run autoresearch to optimize my test suite speed"

Or be more specific:

> "Run autoresearch. Goal: reduce bundle size. Command: `pnpm build && du -sb dist`. Metric: bundle_kb, lower is better. Files in scope: webpack.config.js, src/"

The agent will:
1. Ask any clarifying questions (or infer from context)
2. Create a git branch (`autoresearch/YYYYMMDD-HHMMSS`)
3. Generate `autoresearch.md`, `autoresearch.sh`, and optionally `autoresearch.checks.sh`
4. Run a baseline measurement
5. Start the optimization loop

### Monitor progress

The agent reports status every 5 experiments:

```
🔬 Autoresearch: 12 runs | 8 kept | best: 32.1s (-29.1% from baseline)
```

### Resume a session

If the agent's context resets or you start a new chat, just say:

> "Resume autoresearch"

The agent reads `autoresearch.md` and `autoresearch.jsonl` to pick up where it left off.

### Stop

Interrupt anytime. The session files persist — you can resume later or review results.

---

## How It Works

### Session Files

The skill creates these files in your project root:

| File | Purpose |
|------|---------|
| `autoresearch.md` | Session document — objective, metrics, scope, experiment log. Enough for a fresh agent to resume. |
| `autoresearch.sh` | Benchmark script — runs the workload, outputs `METRIC name=value`. |
| `autoresearch.checks.sh` | *(optional)* Backpressure checks — tests, types, lint. Failures block keeping a change. |
| `autoresearch.jsonl` | Append-only log — one JSON line per experiment run. |

### The Loop

```
┌─────────────────────────────────────────────┐
│                                             │
│  1. Generate idea (review what's been tried)│
│  2. Implement change (small, atomic)        │
│  3. Commit                                  │
│  4. Run benchmark (autoresearch.sh)         │
│  5. Run checks (autoresearch.checks.sh)     │
│  6. Compare to current best                 │
│  7. Better? Keep. Worse? git revert.        │
│  8. Log to jsonl + update session doc       │
│  9. Target met? Stop. Otherwise → 1.       │
│                                             │
└─────────────────────────────────────────────┘
```

### Design Principles

- **Atomic changes** — One idea per experiment, easy to evaluate and revert
- **Full history** — Every run logged, nothing lost
- **Resumable** — Session doc + jsonl = complete state
- **Branch-isolated** — All work on a dedicated git branch
- **Domain-agnostic** — The skill is infrastructure; your benchmark script encodes domain knowledge

---

## Credits

- [Andrej Karpathy](https://github.com/karpathy) — original [autoresearch](https://github.com/karpathy/autoresearch) concept
- [davebcn87](https://github.com/davebcn87) — [pi-autoresearch](https://github.com/davebcn87/pi-autoresearch) implementation for pi

---

## License

MIT — see [LICENSE](LICENSE).
