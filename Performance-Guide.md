# Performance Guide

Nodus is implemented in Python. Its performance target is automation workloads — I/O, orchestration, and light computation — not CPU-bound numerical processing.

## Profiler

```bash
nodus profile script.nd
```

The profiler reports:
- Opcode execution counts
- Per-function timing
- Scheduler stats and task execution metrics

## Sandbox Limits

Execution limits can be set on the CLI for any script:

```bash
nodus run script.nd --step-limit 100000   # max VM instructions
nodus run script.nd --time-limit 5        # max seconds (wall clock)
nodus run script.nd --output-limit 20000  # max stdout characters
```

When a limit is exceeded, the VM raises `RuntimeLimitExceeded` (reported as `kind = "sandbox"` in error output).

### Filesystem Limits

```bash
nodus run script.nd --allow-paths /data/safe,/tmp
```

Restricts `read_file`, `write_file`, `append_file`, `mkdir`, `list_dir`, and `exists` to the specified paths.

## Runtime Sandbox Limits (Embedding API)

When embedding, all limits are configured in the `NodusRuntime` constructor:

```python
from nodus import NodusRuntime

rt = NodusRuntime(
    max_steps=100_000,       # VM instruction count cap
    timeout_ms=5000,         # wall-clock timeout in milliseconds
    max_stdout_chars=10_000, # captured stdout cap
    allowed_paths=["/data"], # filesystem allowlist
    allow_input=False,       # disallow input()
    max_frames=100,          # call stack depth limit
)
```

Six limit types are implemented: steps, timeout, stdout, allowed paths, input, and call stack depth. Memory limits are the one remaining gap — planned for a future release.

## Bytecode Optimizer

The optimizer runs automatically before execution. It applies these passes:

- **Constant folding** — computes constant expressions at compile time
- **Unreachable instruction removal** — removes dead code after unconditional jumps
- **Jump-target simplification** — collapses chains of jumps
- **Constant canonicalization** — deduplicates constants
- **Trivial stack cleanup** — removes `PUSH_CONST` followed by `POP`

Disable the optimizer for debugging or benchmark comparison:

```bash
nodus run script.nd --no-opt
```

## Bytecode Caching

Compiled bytecode is cached in `.nodus/cache/` as `.ndsc` files. On subsequent runs, unchanged modules are loaded from cache rather than recompiled. Cache integrity is validated with SHA-256 of the source file.

Clear the cache:

```bash
nodus cache clear
```

## Incremental Compilation

The module dependency graph is persisted in `.nodus/deps.json`. On each run, only modules with changed dependencies are recompiled. Inspect the graph:

```bash
nodus deps
```

## VM Dispatch

The VM uses a dict dispatch table (`_build_dispatch_table()`) built once at startup. This replaced the previous `if/elif` chain in v0.7, yielding a **~33% throughput improvement** on compute-heavy benchmarks (388ms → 260ms).

## Scheduler Fairness

The cooperative scheduler uses round-robin execution with a per-task instruction budget (`TASK_STEP_BUDGET`). This ensures no single coroutine starves others indefinitely in multi-coroutine workloads.

Inspect scheduler state from a running script:

```nd
import "std:runtime" as rt
print(rt.scheduler())    // counters, queue sizes, round counts
```

## Optimization Tips

**For automation and I/O workloads:**
- Use the workflow DSL (`workflow`/`goal`) for multi-step pipelines — the task graph executor handles concurrency and dependency resolution efficiently
- Use `async.parallel()` to run independent I/O tasks concurrently
- Use bytecode caching (on by default) to speed up repeated runs of unchanged scripts

**For computation-heavy scripts:**
- Move hot numeric loops to Python host functions registered via `NodusRuntime.register_function()`
- Use `nodus profile` to identify bottlenecks before optimizing
- Keep inner loops free of unnecessary field accesses and function calls

**For multi-module projects:**
- Ensure modules export only what is needed; the compiler resolves imports at compile time
- Use incremental compilation (on by default) to avoid recompiling unchanged modules

## Trace Mode for Analysis

```bash
nodus run script.nd --trace --trace-limit 100
```

Prints each executed VM instruction. Use `--trace-filter <text>` to filter to specific opcodes.

For structured machine-readable traces:

```bash
nodus run script.nd --trace-json --trace-file trace.json
```

## Future Performance Work (Roadmap)

Performance improvements tracked in the [[Roadmap]]:

- **Opcode specialization** — e.g. `ADD_NUM`, `ADD_STR` for hot paths
- **Superinstructions** — combine common instruction sequences
- **Precompiled stdlib bytecode** — avoid stdlib recompilation on every run
- **Memory limit sandbox option** — the one gap in production sandboxing

See [[Roadmap]] for the full list.
