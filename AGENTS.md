# Working on this repo

Built from the Valxel template for a code-execution sandbox for the product's agents. README.md explains the design; this file
is what to know before changing it.

## Commands

```bash
uv sync
uv run pytest
uv run ruff check . && uv run ruff format --check . && uv run mypy
```

Run all of them before you call a change done.

## Where a change goes

| To change | Edit |
| --- | --- |
| What `run_code` accepts and returns | `server.py`, `jobs.py` |
| Where a run happens (local, Kubernetes) | `executors.py`; the program inside the sandbox is `runner.py` |
| Who may run code, how often and how much | `security.py` |
| Configuration | `settings.py` (prefix `SANDBOX_`; auth has no defaults) |

## Conventions

- New behavior goes behind the feature's flag: `flags.enabled("<key>", user=...)`.
- Record what the feature's goal counts with `events.record("<event>")` (from `valxel`): categories only, never a person.
- Audit records (`valxel.audit`) carry ids only; never field values.
- No PHI, tokens or message content in logs, spans, events or error reports.
- Model-written code runs only in a fresh, single-use sandbox with no network; never in this process.
- Limits (time, memory, output size) are enforced by the executor, not by the code it runs.

## Don't edit

- `src/sandbox/flags.py` and `src/sandbox/errors.py`: the platform keeps them exact. Change them in valxel-platform/agentic-sdlc.
- The `valxel` library (audit, events, cohorts, telemetry): a dependency, pinned to one version per
  product in `pyproject.toml`. Change it in valxel-platform/valxel-py.
- `.github/workflows/security.yml`, `.github/scripts/`, `contracts/audit/`, `contracts/events/`:
  managed by the platform.
