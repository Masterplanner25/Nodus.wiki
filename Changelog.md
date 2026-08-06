# Changelog

All notable changes to Nodus are documented here. The canonical, complete history for the v4.0.x line lives in the [repository CHANGELOG](https://github.com/Masterplanner25/Nodus/blob/main/CHANGELOG.md).

---

## v4.1.1 — 2026-08-05

> Patch release. Install: `pip install nodus-lang==4.1.1`.

### Fixed

- **Closures crossing the module boundary (ASYNC-MOD-003, #339).** A module function runs in a detached VM whose `code` is the module's bytecode. Top-level `Closure` arguments were wrapped so they dispatched back through the caller, but a closure nested **inside a list, map, or record** was not — so its address, an index into the *caller's* bytecode, was executed against the *module's* instructions. Under the CLI that raised `Stack underflow`; under `NodusRuntime` the task body silently never ran and `ok` was still `True`. Any `.nd` library taking callbacks in a container was affected, not just the stdlib.
- `std:async.parallel` and `std:async.series` work as documented as a result — including with pre-built coroutines and with tasks that `sleep()`.

### Known

- `std:async.worker_pool` and `std:async.pipeline` are still non-functional (#339 remains open). They spawn coroutines onto the detached VM's own scheduler, which nothing drives, so work is silently dropped. Use the `coroutine()` / `spawn()` / `run_loop()` built-ins directly.

## v4.1.0 — 2026-07-10

> Minor release. Install: `pip install nodus-lang==4.1.0`. First new language syntax since v4.0.

### Added

- **`match` expression (#308)** — value dispatch. Arms compare with `==`, first match wins, `_` is the catch-all and must be last. It is an expression, so it composes as a `let` RHS, a `return` value, or nested in another `match`. Value matching only; no destructuring or binding patterns yet.
- **`break` and `continue` (#309)** — both work in `while`, C-style `for`, and `for … in`. `continue` still runs a C-style `for`'s increment. Compile-time error outside a loop, or when crossing a `try`/`catch`/`finally` boundary. No new opcodes.
- `agent_call_async` / `agent.call_async` — agent fan-out overlaps instead of serializing (#294).

### Fixed

- Workflow/goal `after` cycles are rejected when the graph is built; `run_workflow()` returns an err record with `kind = "workflow_error"` (#323).
- Workflow resume no longer re-executes the workflow or clobbers the caller's VM (#322, #328).
- Async fan-out shares one HTTP client (#295).

## v4.0.8 — 2026-06-25

### Fixed

- Stdlib async wrappers (`http.get_async`, `subprocess.run_async`) called from a scheduler coroutine now genuinely overlap instead of silently falling back to synchronous execution (ASYNC-MOD-001, #105). No bytecode break.

## v4.0.5 — Released 2026-06-15

> Current stable. Install: `pip install nodus-lang`.

### Stability graduations

- `spawn`, `coroutine`, `channel`: Experimental → Mostly Stable
- `workflow`, `goal`, `step`: Experimental → Mostly Stable
- `yield expr`: Mostly Stable → Stable
- Language Stability Index updated; string interpolation corrected to Stable; compound assignment row added; coverage gate updated to 70%

### Companion tooling

- **nodus-vscode v0.1.0** — VS Code extension (Marketplace: MasterplanInfiniteWeave)
- **nodus-jupyter v0.1.0** — Jupyter kernel (`pip install nodus-jupyter`)
- **nodus-mcp-server** — Standalone MCP tool server (GitHub)
- **nodus-run-action v1.0.0** — GitHub Action (`uses: Masterplanner25/nodus-run-action@v1`)
- **nodus-adapter-base v0.1.0** — Channel adapter base (`pip install nodus-adapter-base`)

---

## v4.0.4 — Released 2026-06-13

> Patch release. Install: `pip install nodus-lang==4.0.4`.

### Fixed

- **#254 (`identity.session_id()` nil in child VMs):** `module.py` now propagates `session_id` to child VMs alongside `trace_id`.
- **#255 (retry stderr noise on eventual success):** Per-attempt error trace suppressed when a step will be retried; only printed on permanent failure.

---

## v4.0.3 — Released 2026-06-11

> Patch release. Install: `pip install nodus-lang==4.0.3`.

### Fixed (9 bugs from Sentinel evaluation against v4.0.2)

- **#225** `tool.register` in imported module → re-execution storm
- **#226** `step with { retries: N }` no-ops under `nodus run`
- **#227** State vars invisible in string interpolation
- **#228** `let` in `for` loop — no per-iteration binding
- **#229** `run_loop()` swallows coroutine errors
- **#230** `tool.register` JSON-Schema form crashes at invoke
- **#231** `time.format()` garbled with strftime tokens
- **#232** `nodus test` UnicodeEncodeError on Windows
- **#233** `nodus test` rejects `../lib/x` from tests/ subdir

### Added

- **#252** Stdlib contract test suite (87 tests, `NODUS_RUN_CONTRACTS=1`)

---

## v4.0.2 — Released 2026-06-10

> Patch release. Install: `pip install nodus-lang==4.0.2`. Full 35-package ecosystem live.

### Fixed

- **#207/#208 (`@exactly_once` broken):** Idempotency not enforced; return value always nil.
- **#209 (`allowed_commands` not enforced):** Blocked binaries ran freely in embedded mode.
- **#210 (`@retry` silent skip):** Function body ran 0 times when nodus-retry was missing.
- **#212 (`event_sinks` never fires):** Sink callable wired but never called.

### Added

- **#211 (trailing comma):** `[1i, 2i,]` is now valid syntax in list/map literals and calls.
- **#213 (`channel()` docs):** Correct positional API documented (`channel(2i)` not `channel(maxsize=N)`).

---

## v4.0.1 — Released 2026-06-10

> Patch release. Install: `pip install nodus-lang==4.0.1`.

### Added

- **`@exactly_once` / `@retry` decorators** — idempotency and retry as first-class annotations.
- **`+=`, `-=`, `*=`, `/=` compound assignment** operators.
- **Multiline expressions** — list literals and function calls can now span lines.
- **`std:math` bit ops** — `math.bit_and`, `math.bit_or`, `math.bit_xor`, `math.bit_not`, `math.bit_shift_left`, `math.bit_shift_right`.
- **`allowed_commands` / `allowed_hosts` sandbox allowlists** — embedding API and CLI.
- **`event_sinks` / `coroutine_timeout_ms` / `get_execution_stats`** — embedding API additions.
- **`clear_shared_state()`** — runtime state reset.
- **Bounded channels** — `channel(N)` creates a channel with capacity N.

---

## v4.0.0 — Released 2026-06-04

> Published to PyPI. 35-package companion ecosystem now fully live.

### Added (Phase 6 — AI-native primitives)

- **`std:identity`** — `identity.trace_id()`, `identity.session_id()`, `identity.execution_unit_id()`. Trace ID auto-propagated into every `RuntimeEvent`.
- **`std:effects`** — Exactly-once semantics: `effect_resolve`, `effect_pending`, `effect_complete`, `effect_action_id`. `NodusRuntime.set_effect_store()` for Python-host injection.
- **`std:sys`** — Versioned syscall dispatch: `syscall("sys.v1.memory.get", payload)`, `syscall_list()`.
- **`std:retry`** — Optional wrapper around `nodus-retry` package: `retry.call(func, policy_map)`.
- **`std:circuit_breaker`** — Optional wrapper around `nodus-circuit-breaker`: `cb.create/call/state/reset`.
- **`std:memory` namespace ops** — `memory.recall_from(ns, key)`, `memory.recall_all(ns)`, `memory.share(ns, key, val)`.
- **Third-party library imports** — `import "library-name"` resolves via `[project.entry-points."nodus.nd"]` after pip install. No additional setup.
- **HandlerContract** — `tool.register()` now accepts `effects` and `returns_schema`; violations produce `contract_violation` error records.
- **`tools/nodus_gate --contracts` flag** — 6 smoke-test checks on HandlerContract infrastructure.

### Added (original v4.0.0 scope)

- **String interpolation** — `"\(expr)"` syntax. Formatter round-trips correctly. 39 new tests.
- **`std:tool`** — Dynamic tool registry: `register`, `invoke`, `lookup`, `list_tools`, `has`, `unregister`. `NodusRuntime.tool_registry` Python-side wrapper.
- **`std:test`** — Full test framework: 11 assertions, suite/case API, fixtures, parameterized tests, async virtual clock, CLI `nodus test`.
- **`std:http`** — 19 public functions: sync and async verbs, SSE, streaming via channels.
- **`std:subprocess`** — `run`, `shell`, `spawn`, async variants, `shell_quote`.
- **`std:time`** — 7 datetime constructors, 6 duration constructors, chrono-format engine.
- **`std:hash`** — 15 hash functions, 5 HMAC functions, constant-time compare.
- **`std:encoding`** — base64, hex, URL percent-encoding.
- **`std:secrets`** — `random_bytes`, `random_int`, UUID v4/v7, token generators.
- **`std:env`** — `get`, `set`, `unset`, `has`, `list`, `list_keys`.
- **`std:bool`** — `bool.equal(x, bool_value)`.
- **Doc-vs-code gate** — `python -m tools.nodus_gate.cli --all` (static, runtime, closed-issues).
- **Err record location fields** — all err records carry `path`, `line`, `column`, `stack`, `origin`.
- **Cyclic workflow** returns err record (`kind: "workflow_error"`, `category: "cyclic_workflow"`) instead of plain dict.
- **IEEE 754 div/zero** — float division by zero returns `inf`/`nan` instead of throwing.
- **`len()`, `count()`, `range()`** return `int`.
- **`math.floor()`, `math.ceil()`, `math.round()`** return `int`.

### Breaking Changes

- `type(1.0)` returns `"float"` not `"number"` — update checks to `math.is_float(x)`.
- `0 == false`, `1 == true`, `"" == false` are all `false` — number-family coercion (`1i == 1.0`) preserved.
- `index_of()` / `last_index_of()` return `nil` for not-found (was `-1`).
- Float division by zero returns `inf`/`nan` instead of throwing.

---

## v3.0.2 — 2026-05-25

### Fixed

- **BUG-V31E-01:** `1I` uppercase integer suffix parse error now present in wheel.
- **BUG-V31E-02:** `math.log(n, base)` now computes correctly (v3.0.1 silently computed `ln(base)` and ignored `n`).
- `strings.split(x)` wrong-arity now produces a Nodus-voice type error instead of "Stack underflow".

---

## v3.0.1 — 2026-05-25

Patch release for 22 issues from the v3.0.0 stress-test eval.

### Fixed

- `json.parse` type-check returns err record instead of throwing VM error.
- `math.sqrt(-1)` returns `value_error` err record instead of throwing.
- `math.log`, `math.pow`, `fs.mkdir`, `fs.delete`, `path.relative`, `path.absolute` now exposed in stdlib.
- `catch (err)` with parentheses accepted in addition to `catch err`.
- `NodusRuntime.run_source(host_globals=...)` now correctly forwards host globals.
- Python exceptions from host-registered functions now propagate to the Python caller.
- Imports inside function bodies and `if`/`else` blocks now work correctly.
- `strings.is_blank` correctly returns `true` for whitespace-only strings.
- `path.join` accepts a list of path segments.
- `path.ext("file.nd")` returns `".nd"` (was `"nd"`).

---

## v3.0.0 — 2026-05-25

**v2.1.1 is the last v2.x release. v3.0 folds all v2.2 fixes and breaking language changes.**

### Breaking Changes

- **`{foo: bar}` is now a record literal** — bare identifier keys are field names, not variable lookups. Use `{"foo": bar}` for maps.
- **`fs.*` and `json.*` errors are returned, not thrown** — check `type(result) == "error"`.
- **Integer type** — `42i` literals, `type(42i) == "int"`. Plain `42` is still `"float"`.
- **`err.payload` is always present** — never absent on runtime errors.
- **New `err.kind` values** — `"io_error"`, `"parse_error"`, `"type_error"`, `"math_error"`, `"value_error"`.

### Added

- `std:env` module.
- `else if` syntax.
- `utils.get(map, key, default)` — safe map access with default.
- `finally` now runs correctly in all five exit paths.
- `err.line`, `err.column`, `err.path`, `err.stack` documented.
- Migration guide: `docs/migration/v2-to-v3.md`.

---

## v2.1.1 — 2026-05-24

### Security (CRITICAL)

- **`allowed_paths` sandbox bypassed via `std:fs`** — `fs.read`, `fs.write`, `fs.append`, and all other `fs.*` functions now enforce `NodusRuntime(allowed_paths=...)`. Previously, routing calls through the stdlib module bypassed sandbox checks.

---

## v2.1.0 — 2026-05-24

### Added

- `has_key(map, key)` builtin — O(1) map membership testing.
- Modulo `%` operator.
- Scientific notation literals (`1e3`, `2.5e-4`).
- `strings.replace(s, old, new)` / `str_replace` builtin.

### Fixed

- `json.parse` returns maps, not records — `obj["key"]`, `keys(obj)`, `has_key(obj, "key")` all work.
- `NodusRuntime.run_source` no longer raises on error — returns `{"ok": false, ...}`.
- `throw "msg"` now sets `err.kind = "thrown"` (was `"runtime"`).
- Stdlib errors report user call site, not internal stdlib file path.
- `while true { }` (missing parens) gives helpful hint instead of generic parse error.

---

## v2.0.1 — 2026-05-23

### Security (CRITICAL)

- **Path traversal in `fs.*` builtins** — scripts restricted to CWD/project root. Paths that resolve outside the root raise a `sandbox` runtime error.

### Fixed

- UTF-8 BOM files (`\xef\xbb\xbf`) no longer crash the parser.
- 100+ nested parentheses no longer cause `RecursionError` — parser raises clean syntax error at depth 50.

---

## v2.0.0 — 2026-05-23

### Added

- CLI per-command `--help` with usage, options, and examples.
- Project-root-relative imports (bare import paths resolve from project root first).
- Index module support (`import "./utils"` resolves to `utils/index.nd`).
- `nodus run --trace-imports` flag.
- `nodus run --strict` — explicit file path required, no project auto-discovery.
- `nodus status` — reports project root and entry file for current directory.
- `memory.has(key)` / `memory_has(key)` builtin.
- Execution trace (`--trace`) now writes to stderr with structured `[trace]` prefix.
- `llms.txt` AI crawler index.

### Changed

- `nodus --help` shows `nodus init` instead of internal `package-init` alias.
- Parser error messages use human-readable terms instead of raw token names.

---

## v1.0.0 — 2026-03-15

**The first stable release. The Nodus opcode set is frozen.**

### Highlights

- **`finally` block support** — all five exit paths handled correctly.
- **Opcode set frozen** — 47 stable opcodes. `BYTECODE_VERSION = 4`.
- **`NodusRuntime` in `nodus.__all__`** — canonical embedding import.
- **Structured `throw` values** — non-string values preserved as `err.payload`.
- **Module system declared stable** — live bindings, re-exports, circular detection.

### Breaking Change

`BYTECODE_VERSION` bumped from 3 to 4. All `.ndsc` cache files are automatically invalidated.

---

## v0.9.x / v0.8.x / v0.7.x / v0.5.x / v0.4.x / v0.3.x / v0.2.0

Pre-stable releases. See the [repository CHANGELOG](https://github.com/Masterplanner25/Nodus/blob/main/CHANGELOG.md) for full history.

---

_Complete changelog: [`CHANGELOG.md`](https://github.com/Masterplanner25/Nodus/blob/main/CHANGELOG.md) in the repository._
