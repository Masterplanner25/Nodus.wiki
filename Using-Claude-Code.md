# Using Claude Code with Nodus

See also: [[Using Codex]]

A language skill for [Claude Code](https://claude.ai/code) is available that teaches Claude the idioms, gotchas, and workflow patterns specific to Nodus. Install it once per project: the `CLAUDE.md` rules apply in every session, and Claude loads the skill when you work on Nodus code.

## Installation

Two files to download from the [`skills/`](https://github.com/Masterplanner25/Nodus/tree/main/skills) directory of the Nodus repo. Neither ships inside `pip install nodus-lang`; `nodus docs` prints links to the copies matching your installed version.

| File | Where to put it | Purpose |
|------|----------------|---------|
| `nodus.skill` | `.claude/skills/nodus/SKILL.md` | Deep Nodus reference - Claude loads it when you work on Nodus code |
| `project-CLAUDE.md` | `CLAUDE.md` (project root) | Always-loaded critical rules for every session |

```bash
mkdir -p .claude/skills/nodus

# Skill - deep reference
curl -L https://github.com/Masterplanner25/Nodus/raw/main/skills/nodus.skill \
     -o .claude/skills/nodus/SKILL.md

# Project CLAUDE.md template - always-on rules
curl -L https://github.com/Masterplanner25/Nodus/raw/main/skills/project-CLAUDE.md \
     -o CLAUDE.md
```

`nodus.skill` is a Markdown file with skill frontmatter (`name`, `description`). Do not put it in `.claude/commands/` under its own name: Claude Code loads only `.md` files from that folder, so it would be ignored.

Edit `CLAUDE.md` to fill in your project name.

## What the skill covers

The skill is built from the Nodus source and test suite, and is updated at each release - every example in it was executed before inclusion. It teaches Claude:

**Language rules**
- Record vs map distinction - when to use dot access vs bracket access, and the exact runtime errors each mixing mistake produces
- A `let` is writable from a function or closure at every scope, module top level included (fixed in 5.8.0); no map workaround is needed
- `+=`, `-=`, `*=`, `/=` work; there is no `**` (use `math.pow`)
- `print()` is single-argument - use `\(expr)` interpolation for multi-value output
- Expressions cannot span lines - keep function calls and list literals on one line

**Coroutines and channels**
- `spawn()` accepts a zero-argument function directly, or a `coroutine(...)` value when you need the handle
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
- Nodus (`pip install nodus-lang`); the skill's frontmatter names the release it was written against

The skill file is a single Markdown file - no additional dependencies.

## Updating

When a new Nodus release ships, download the updated `nodus.skill` from the [latest GitHub release](https://github.com/Masterplanner25/Nodus/releases/latest) and replace `.claude/skills/nodus/SKILL.md`.
