# Contributing to orca

The most valuable contribution is **an adapter for a worker CLI you use.** I only wired
up the handful of agents I run myself — there are many more out there, and the whole
point of orca is that you should be able to plug in your own.

## How an adapter works

An adapter is a small entry in the `ADAPTERS` registry in `orchestrator.py`. Each one is
a dict with four things:

```python
"myagent": {
    "name":  "My Agent",          # human-readable name (shown by `doctor`)
    "login": "myagent login",     # the command a user runs to authenticate
    "build":  build_myagent,      # how to launch the worker
    "extract": extract_myagent,   # how to pull the clean answer + session id back out
},
```

You implement two functions.

### 1. `build_<name>(ctx) -> (argv, stdin_text)`

Return the command to run and the text to pipe to its stdin (or `None`). `ctx` carries
what the run needs:

- `ctx["prompt"]` — the task prompt for this worker
- `ctx["session"]` — a prior session id to resume, or `None`
- `ctx["model"]` — a model override, or `None`
- `ctx["max_turns"]`, `ctx["cwd"]`, `ctx["timeout"]`

Model it on the built-in `build_cmd`:

```python
def build_myagent(ctx):
    argv = ["myagent", "--print", "--yes"]        # non-interactive / headless flags
    if ctx["session"]:
        argv += ["--resume", ctx["session"]]
    if ctx["model"]:
        argv += ["--model", ctx["model"]]
    return argv, ctx["prompt"]                    # prompt goes over stdin here
```

The worker **must run headless** (no interactive prompts) and should stream its output to
stdout — orca captures stdout+stderr into `worker.log`.

### 2. `extract_<name>(ctx, log_text)`

Turn the raw `log_text` into the two artifacts orca needs:

- Write the clean final answer to `ctx["output_path"]`.
- Write the worker's session id (for resuming) to `ctx["session_path"]`, if the CLI
  exposes one.

Keep it defensive — if you can't find a clean answer, fall back to writing `log_text`
so nothing is lost. See `extract_cmd` / `extract_codex` for real examples of parsing a
JSONL transcript vs. plain stdout.

### 3. Register it

Add your adapter to the `ADAPTERS` dict, and (optionally) to `AUTO_ORDER` if it should
be picked up by auto-detection.

## Quick path: no code, just `--worker-cmd`

If you only need it occasionally, you don't have to write an adapter at all. Pass any
command and orca runs it with `$WORKER_PROMPT` in the environment:

```bash
python3 orchestrator.py dispatch "$RUN_DIR" task --worker-cmd 'myagent -p "$WORKER_PROMPT"' -
```

Use this to prototype; promote it to a real adapter once you're happy with the flags.

## Guidelines

- **Keep `orchestrator.py` dependency-free.** It's intentionally a single stdlib-only
  file. Please don't add pip dependencies.
- **Test your adapter** by running `doctor`, a single `dispatch`, and a 2-task `batch`,
  and confirm `output.txt`, `session.txt`, and `status.json` are all correct.
- **One adapter per PR** where possible, with a line added to the adapter table in the
  README and a note on how to authenticate.

Thanks for extending it — new agents are exactly what makes this more useful for
everyone.
