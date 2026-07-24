# orca

**Orchestrate CLI agents.** A single Python tool that decomposes a task, dispatches
autonomous **headless CLI worker agents** in parallel, collects their results as
durable on-disk artifacts, and lets a coordinator (e.g. Claude Code) verify and
synthesize them.

The idea: **spend the expensive model on thinking, spend cheap models on typing.**
A capable model orchestrates — it plans and hands out small, well-scoped instructions —
while cheaper headless CLIs running open-source models do the actual writing. It's how
I run large jobs (like modularizing ~14k lines of code) on a tiny budget. See the
write-up: [mokshit.jainparichay.in/blog/my-ai-coding-setup](https://mokshit.jainparichay.in/blog/my-ai-coding-setup).

## Why headless CLI workers?

- **Durable, auditable artifacts.** Every worker leaves `prompt.txt`, `worker.log`,
  `output.txt`, `session.txt`, and `status.json` on disk — re-inspectable and shareable.
- **Structured telemetry.** `status.json` records adapter, state, exit code, duration,
  and session id per task.
- **Context hygiene.** Worker output stays on disk; the coordinator reads back only the
  clean `output.txt`, not each worker's full stream.
- **Event-driven, not polling.** Launch a worker in a background shell and the
  coordinator gets out of the way; when the worker exits, it resumes, reads the output,
  and verifies. No tokens burned waiting on a 30–60 minute job.

## Install

Requires Python 3.9+ and at least one worker CLI on your `PATH` (see below). No Python
dependencies — it's a single stdlib-only module.

**With [pipx](https://pipx.pypa.io) (recommended)** — gives you a global `orca` command:

```bash
pipx install git+https://github.com/mokbhai/orca      # from GitHub
# or, from a local clone:
pipx install .
orca doctor                                           # show which worker CLIs are installed
```

**Or run the script directly**, no install:

```bash
git clone https://github.com/mokbhai/orca && cd orca
python3 orchestrator.py doctor
```

The rest of this README uses the installed `orca` command; if you're running the script
directly, substitute `python3 orchestrator.py` for `orca`.

## Worker adapters

`orca` talks to workers through pluggable **adapters**. Built-in:

| Adapter | Worker CLI | Login |
|---|---|---|
| `cmd` | Command Code | `cmd login` |
| `agent` | Cursor Agent | `agent login` |
| `opencode` | OpenCode | `opencode auth login` |
| `claude` | Claude Code | sign in on first run |
| `codex` | Codex | `codex login` |
| `kimi` | Kimi Code | `kimi login` |

Auto-detection picks the first installed one (`cmd → agent → opencode → claude → codex →
kimi`). Override per run with `--adapter`, or globally with `WORKER_ADAPTER`.
**Bring your own** — see [CONTRIBUTING.md](CONTRIBUTING.md) to add an adapter for the CLI
you use.

## Quickstart

```bash
RUN_DIR="$(orca new-run)"        # fresh run directory

# One worker
orca dispatch "$RUN_DIR" summarize - <<< "Summarize the architecture of ./src."

# Many workers in parallel from a manifest (see examples/batch.example.json)
orca batch "$RUN_DIR" examples/batch.example.json --max-parallel 5

# Inspect
orca status "$RUN_DIR"              # table: state, exit, session, preview
orca output "$RUN_DIR" summarize    # a worker's clean final answer
```

Every worker's artifacts land in `<RUN_DIR>/tasks/<task_id>/`.

## Resuming workers

Each completed worker records its session id, so you can send a follow-up to a worker
that already has its context:

```bash
orca dispatch "$RUN_DIR" fix-r2 --resume-from fix - <<< "Handle the escaped-quote case and re-run the tests."
```

## Subcommands

`new-run` · `dispatch` (one worker) · `batch` (many, parallel) · `status` · `output` ·
`doctor`. Run `orca <cmd> --help` for flags.

## Using it as an orchestration engine

`orca` is the dispatch layer. The reasoning layer — how you decompose a task, plan
stages, and verify results — lives in the coordinator that calls it. The `docs/`
folder ships the two workflows I use with Claude Code:

- [`docs/orchestrate-skill.md`](docs/orchestrate-skill.md) — decompose → dispatch → verify → synthesize.
- [`docs/build-features-autonomously-skill.md`](docs/build-features-autonomously-skill.md) — an unattended feature-building loop.

## License

MIT © Mokshit Jain. See [LICENSE](LICENSE).
