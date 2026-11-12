# Using Codex with Nodus

See also: [[Using Claude Code]]

A Codex-native skill for Nodus v5 is available that teaches Codex the idioms, gotchas, workflow patterns, and runtime traps specific to Nodus. Install it once; Codex can auto-trigger the skill in Nodus projects, or you can invoke `$nodus` explicitly.

## Installation

Two assets to copy from the [`skills/`](https://github.com/Masterplanner25/nodus-lang/tree/main/skills) directory:

| File | Where to put it | Purpose |
|------|----------------|---------|
| `nodus/` | `$CODEX_HOME/skills/nodus` or `~/.codex/skills/nodus` | Codex skill folder with lightweight entrypoint plus on-demand references |
| `project-AGENTS.md` | `AGENTS.md` (project root) | Always-loaded critical rules for every session |

```bash
# Install the Codex skill folder
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/nodus "${CODEX_HOME:-$HOME/.codex}/skills/nodus"

# Project AGENTS.md template - always-on rules
cp skills/project-AGENTS.md AGENTS.md
```

If you prefer downloading directly from GitHub instead of cloning the repo, download:

- `skills/project-AGENTS.md`
- every file under `skills/nodus/`

and preserve the folder structure exactly under `~/.codex/skills/nodus`.

Edit `AGENTS.md` to fill in your project name if needed. Once the files are in place, start Codex in the project directory. Codex can pick the skill automatically when `.nd` files or Nodus topics are in play.

## What the Codex skill covers

The skill is distilled from the Nodus v5 source, docs, and verified examples. It teaches Codex:

**Language rules**
- Record vs map distinction - when to use dot access vs bracket access, and the exact runtime errors each mixing mistake produces
- The closure outer-let restriction and the map-as-shared-state workaround
- `+=`, `-=`, `*=`, `/=` work — use them freely; in closures use a map for shared mutable state
- `print()` is single-argument - use `\(expr)` interpolation for multi-value output
- List literals and function calls should stay on one line when newline termination matters

**Coroutines and channels**
- `spawn()` takes a coroutine value, not a function literal - create the coroutine first, then `spawn(c)`, then `run_loop()`
- Channels are language built-ins - `channel()`, `send()`, `recv()`, `close()` - no import needed
- The 200ms default execution deadline and how to override it (`--time-limit N` or `NodusRuntime(timeout_ms=None)`)

**Workflows**
- Results are maps - always bracket notation: `r["steps"]["step_name"]`
- Step results must be JSON-serializable - return maps (`{"k": v}`), not records (`{k: v}`)
- `checkpoint` records inside a step body, or inside a function started with `durable_spawn` (5.16.0)
- `retry_delay_ms > 0` makes retries async - use `try/catch` inside the step body for synchronous retry

**References on demand**
- A quickstart file for the highest-frequency Nodus rules
- Idioms for Python-to-Nodus translation traps
- Modules/import guidance for stdlib and companion libraries
- Error patterns for parser/runtime/import failures
- Verified example programs to adapt safely

## Numeric literals note

Bare numbers are floats: `42` -> `type()` returns `"float"`, `str(42)` -> `"42.0"`.
Use the `i` suffix for integers: `42i` -> `type()` returns `"int"`, `str(42i)` -> `"42"`.
Use integers for counters, indices, and workflow state - floats for measurements.

## Requirements

- Codex
- Nodus v5.0.0+ (`pip install nodus-lang`)

The skill is a normal Codex skill folder with `SKILL.md`, `agents/openai.yaml`, and reference files.

## Updating

When a new Nodus release ships, replace your local `skills/nodus/` folder and `AGENTS.md` template with the latest versions from the repository.