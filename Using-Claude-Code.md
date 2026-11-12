# Using Claude Code with Nodus

See also: [[Using Codex]]

A language skill for [Claude Code](https://claude.ai/code) is available that teaches Claude the idioms, gotchas, and workflow patterns specific to Nodus v5. Install it once; Claude applies Nodus-specific rules automatically for the rest of your session.

## Installation

Two files to download from the [`skills/`](https://github.com/Masterplanner25/nodus-lang/tree/main/skills) directory:

| File | Where to put it | Purpose |
|------|----------------|---------|
| `nodus.skill` | `.claude/commands/nodus.skill` | Deep Nodus reference - activates on `.nd` files |
| `project-CLAUDE.md` | `CLAUDE.md` (project root) | Always-loaded critical rules for every session |

```bash
mkdir -p .claude/commands

# Skill - deep reference
curl -L https://github.com/Masterplanner25/nodus-lang/raw/main/skills/nodus.skill \
     -o .claude/commands/nodus.skill

# Project CLAUDE.md template - always-on rules
curl -L https://github.com/Masterplanner25/nodus-lang/raw/main/skills/project-CLAUDE.md \
     -o CLAUDE.md
```

Edit `CLAUDE.md` to fill in your project name. Both files activate automatically when you open Claude Code in the project directory.

## What the skill covers

The skill is built from the Nodus v5 source and test suite - every example in it was executed before inclusion. It teaches Claude:

**Language rules**
- Record vs map distinction - when to use dot access vs bracket access, and the exact runtime errors each mixing mistake produces
- The closure outer-let restriction and the map-as-shared-state workaround
- `+=`, `-=`, `*=`, `/=` work — use them freely; in closures use a map for shared mutable state
- `print()` is single-argument - use `\(expr)` interpolation for multi-value output
- List literals cannot span newlines - use `list_push()` to build complex lists

**Coroutines and channels**
- `spawn()` takes a coroutine value, not a function literal (`coroutine(fn() {...})` first)
- Channels are language built-ins - `channel()`, `send()`, `recv()`, `close()` - no import needed
- The 200ms default execution deadline and how to override it (`--time-limit N` or `NodusRuntime(timeout_ms=None)`)

**Workflows**
- Results are maps - always bracket notation: `r["steps"]["step_name"]`
- Step results must be JSON-serializable - return maps (`{"k": v}`), not records (`{k: v}`)
- `checkpoint` records inside a step body, or inside a function started with `durable_spawn` (5.16.0)
- `retry_delay_ms > 0` makes retries async - use `try/catch` inside the step body for synchronous retry

**Standard library**
- The stdlib module surface with return-type gotchas
- `json.parse()` returns a map (not a record) - bracket access only
- `hash.sha256(x)` returns a hash object - call `.to_hex()` to get a string
- `len()` returns `int`, not `float`

**20 contrast pairs** showing Python-shaped code vs idiomatic Nodus (counter increment, mutable closures, async patterns, workflow results, hashing, tool naming, and more).

**15 verified complete programs** covering: hello world, recursion, records vs maps, error handling, collections, string manipulation, JSON round-trip, linear workflow, parallel steps, producer-consumer channels, generators, record-with-methods, hashing, in-memory session store, and a full ETL pipeline.

## Numeric literals note

Bare numbers are floats: `42` -> `type()` returns `"float"`, `str(42)` -> `"42.0"`.
Use the `i` suffix for integers: `42i` -> `type()` returns `"int"`, `str(42i)` -> `"42"`.
Use integers for counters, indices, and workflow state - floats for measurements.

## Requirements

- Claude Code (CLI or desktop app)
- Nodus v5.0.0+ (`pip install nodus-lang`)

The skill file is a single `.skill` Markdown file - no additional dependencies.

## Updating

When a new Nodus release ships, download the updated `nodus.skill` from the [latest GitHub release](https://github.com/Masterplanner25/nodus-lang/releases/latest) and replace the old file in `.claude/commands/`.