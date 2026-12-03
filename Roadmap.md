# Roadmap

Nodus v6.1.0 is the current stable release, and the full [companion ecosystem](https://github.com/Masterplanner25/Nodus/blob/main/docs/ecosystem/README.md) is live on PyPI.

The entries below are a dated record of what each release contained. They are
not maintained after the fact — a package count in one of them is what was true
that day, and the link above is the count that is true now.

## v4.1.1 — Released 2026-08-05

Patch: a closure passed to a module function **inside a list, map, or record** ran against the module's bytecode instead of the caller's — `Stack underflow` under the CLI, a silent no-op under `NodusRuntime` (ASYNC-MOD-003, #339). This affected every `.nd` library taking callbacks in a container, not just the stdlib. `std:async.parallel` and `std:async.series` work as a result; `worker_pool` and `pipeline` remain broken (#339 stays open).

## v4.1.0 — Released 2026-07-10

Minor: first new language syntax since v4.0.

- **`match` expression** for value dispatch (#308)
- **`break` / `continue`** in every loop form (#309)
- `agent_call_async` / `agent.call_async` so agent fan-out overlaps (#294)
- Workflow/goal `after` cycles rejected when the graph is built (#323); resume no longer re-executes the workflow or clobbers the caller (#322, #328); async fan-out shares one HTTP client (#295)

Backward-compatible; no bytecode break.

## v4.0.8 — Released 2026-06-25

Patch: stdlib async wrappers (`http.get_async`, `subprocess.run_async`) now genuinely overlap instead of falling back to sync (ASYNC-MOD-001, #105).

## v4.0.7 — Released 2026-06-21

Patch: cross-process workflow resume re-binds module imports (REHYDRATE-001, #285).

## v4.0.6 — Released 2026-06-20

Patch: `@retry` annotation no-op fixed (COMPILER-001, #267); spurious "spawned task never executed" warning fixed (WARN-001, #268); `nodus serve`/`worker --help` print usage.

## v4.0.5 — Released 2026-06-15

Stability graduation release. `spawn`/`coroutine`/`channel` and `workflow`/`goal`/`step` promoted from Experimental to Mostly Stable in the Language Stability Index; `yield` promoted to Stable. Companion tooling published: nodus-vscode v0.1.0 (VS Code Marketplace), nodus-jupyter v0.1.0 (Jupyter kernel, PyPI), nodus-mcp-server v0.1.0 (MCP tool server), nodus-run-action v1.0.0 (GitHub Action), nodus-adapter-base v0.1.0 (PyPI).

## v4.0.4 — Released 2026-06-13

Patch: `identity.session_id()` nil in child VMs fixed (#254); retry stderr noise on eventual workflow success suppressed (#255).

## v4.0.3 — Released 2026-06-11

Nine fixes from the Sentinel evaluation against v4.0.2: tool.register re-execution storm, step retries under `nodus run`, state vars in string interpolation, per-iteration `let` bindings, `run_loop()` error swallowing, tool JSON-Schema crash, `time.format()` strftime, Windows Unicode error, `nodus test` sandbox path. Stdlib contract test suite (87 tests) added.

## v4.0.2 — Released 2026-06-10

`pip install nodus-lang`. Bug fixes from the v4.0.1 stress eval: `@exactly_once` idempotency, `allowed_commands` enforcement, `@retry` silent-skip, `event_sinks` callable wiring, trailing-comma syntax. No bytecode break.

## v4.0.1 — Released 2026-06-10

Patch: `@exactly_once`/`@retry` decorators, compound assignment, multiline expressions, `std:math` bit ops, sandbox allowlists, embedding API additions, bounded channels.

## v4.0.0 — Released 2026-06-04

`pip install nodus-lang==4.0.0`. Language feature-complete. 35-package companion ecosystem fully published.

| Goal | Status |
|---|---|
| Phase 6 AI-native primitives (`std:identity`, `std:effects`, `std:sys`, `std:retry`, `std:circuit_breaker`) | ✅ |
| Third-party library entry-point resolution (`import "library-name"`) | ✅ |
| String interpolation `"\(expr)"` (Swift-style) | ✅ |
| `std:tool` dynamic tool registry (MCP-compatible) | ✅ |
| `std:test` test framework | ✅ |
| `std:http`, `std:subprocess`, `std:time`, `std:hash`, `std:encoding`, `std:secrets` | ✅ |
| Equality coercion narrowing (`0 == false` is now `false`) | ✅ |
| `type(1.0)` returns `"float"` (was `"number"`) | ✅ |
| HandlerContract / effects vocabulary on tool.register() | ✅ |
| Doc-vs-code gate (`tools/nodus_gate`) | ✅ |
| Creator validation (Gate 10) | ✅ |
| 35-package companion ecosystem (nodus-mcp, nodus-sdk, nodus-store-sql, etc.) | ✅ Published |

### Breaking Changes in v4.0 (from v3.0.2)

- `type(1.0)` returns `"float"` not `"number"` — update checks to `math.is_float(x)`
- `0 == false` is `false` — explicit type checks required
- `index_of()` / `last_index_of()` return `nil` for not-found (was `-1`)
- Float division by zero returns `inf`/`nan` instead of throwing
- Cyclic workflow returns err record instead of a plain dict
- Err records carry location fields (`path`, `line`, `column`, `stack`, `origin`)

---

## v3.0.2 — 2026-05-25 ✅

Patch release fixing two stress-test eval bugs and a retroactively-disclosed strings.split error message.

- **BUG-V31E-01:** `1I` (uppercase suffix) parse error now present in wheel (was absent from v3.0.1 wheel despite being in source)
- **BUG-V31E-02:** `math.log(n, base)` now computes `log_base(n)` correctly (v3.0.1 ignored `n`)
- **strings.split** arity error now produces a Nodus-voice message instead of "Stack underflow"

---

## v3.0.0 / v3.0.1 — 2026-05-25 ✅

**v3.0 folds the v2.2 bug-fix milestone and all breaking language changes.**

### Breaking changes

- `{foo: bar}` is now a **record literal** — bare identifier keys are field names, not variable lookups. Use `{"foo": bar}` for maps with literal string keys.
- `fs.*` and `json.*` errors are **returned**, not thrown. Check `type(result) == "error"`.
- **Integer type** (`42i` literals, `type(42i) == "int"`). Plain `42` is still float.
- `err.payload` is always present (never absent on runtime errors).
- New `err.kind` values: `"io_error"`, `"parse_error"`, `"type_error"`, `"math_error"`, `"value_error"`.

### Added

- `std:env` — environment variable access
- `else if` syntax (was `else { if ... }` nesting)
- `finally` now runs correctly in all exit paths
- Migration guide: `docs/migration/v2-to-v3.md`

---

## v2.1.0 / v2.1.1 — 2026-05-24 ✅

- **v2.1.1 CRITICAL security fix:** `allowed_paths` sandbox was bypassed via `std:fs` module calls — all `fs.*` functions now enforce `NodusRuntime(allowed_paths=...)` correctly.
- **v2.1.0 additions:** `has_key()` builtin, modulo `%` operator, scientific notation literals, `strings.replace()`, accurate stdlib error call sites, `json.parse` returns maps (not records).

---

## v2.0.0 / v2.0.1 — 2026-05-23 ✅

- **v2.0.1 CRITICAL security fix:** path traversal in `fs.*` builtins — scripts restricted to CWD/project root.
- **v2.0.0 additions:** CLI per-command `--help`, project-root-relative imports, index module support (`path/index.nd`), `--trace-imports`, `nodus status`, `--strict` run mode, `memory.has()`, improved parser error messages, `llms.txt`.

---

## v1.0.0 — 2026-03-15 ✅

**The first stable release. The Nodus opcode set is frozen.**

| Goal | Status |
|---|---|
| Frozen opcode set (47 stable at v1.0; 52 as of 6.1.0), `BYTECODE_VERSION = 4` then 5 | ✅ |
| Stable module system (live bindings, re-exports, circular detection) | ✅ |
| Stable embedding API (`NodusRuntime`) | ✅ |
| `try/catch/finally` — all five exit paths | ✅ |
| Structured `throw` values (`err.payload`) | ✅ |
| Production sandboxing (6 limit types) | ✅ |
| Stable package manager | ✅ |

---

## Near-Term (Post v4.0.0 Publish)

### Compiler

- Symbol resolution improvements
- Optimizer: dead store elimination, constant propagation, branch simplification
- Better diagnostics (source file / line / column per instruction)

### VM

- Opcode specialization (`ADD_NUM`/`ADD_STR` etc.)
- Superinstructions for common sequences
- Precompiled stdlib bytecode

### Tooling

- REPL improvements (richer inspection, multi-module)

### Runtime

- Structured event sinks for `NodusRuntime` host subscribers
- Module loading hooks (intercept/override from embedding API)
- Coroutine scheduler: priority queues, bounded message queues
- Memory limit sandbox option (remaining gap)

### Type System

- Optional record shape types
- Function signature types
- Type-aware linting in `nodus check`

---

## Long-Term Vision

**AI Orchestration Language** — Nodus is well-aligned with workflows, task graphs, runtime services, and event tracing for AI pipeline orchestration.

**Embedded Automation Engine** — Applications embed Nodus to provide scripting, automation logic, and task orchestration via `NodusRuntime`.

**Self-Hosting Compiler** — ✅ Written. [`examples/selfhost/`](https://github.com/Masterplanner25/Nodus/tree/main/examples/selfhost) is a lexer, parser, compiler and optimizer in Nodus that compile themselves to the same bytecode as the Python pipeline, in about 8 s on CPython. Decided 2026-11-29: the Python compiler stays the default, and the VM stays in the host. See [Language Vision §Bootstrapping](https://github.com/Masterplanner25/Nodus/blob/main/docs/language/LANGUAGE_VISION.md#bootstrapping) and [#173](https://github.com/Masterplanner25/Nodus/issues/173).

**Distributed Task Runtime (Experimental)** — Possible evolution for distributed worker execution; not on a fixed timeline.

---

## Completed Architecture Milestones

| Milestone | Status |
|---|---|
| Module system redesign (per-module bytecode, caching, incremental compilation, live bindings) | ✅ |
| Bytecode stability and versioning (`BYTECODE_VERSION`, freeze) | ✅ |
| Runtime architecture split (`runtime/`, `tooling/`, `services/`) | ✅ |
| Embedding API (`NodusRuntime`) | ✅ |
| Package management 1.0 (registry, semver, auth, publish) | ✅ |
| VM dispatch table (~33% speedup) | ✅ |
| Scheduler fairness (round-robin, per-task budget) | ✅ |
| Debugger MVP (breakpoints, stepping, stack traces) | ✅ |
| LSP server (diagnostics, completion, hover, definition) | ✅ |
| DAP adapter | ✅ |
| Workflow persistence and checkpoint/resume | ✅ |
| AI-native primitives (Phase 6) | ✅ |

---

See [[Changelog]] for completed work history.
