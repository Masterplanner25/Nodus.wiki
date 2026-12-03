# Bytecode Reference

> **Frozen at v1.0, 52 stable opcodes as of 6.1.0.** 47 at the freeze (2026-03-15); `MOD` and
> `RESET_LOCAL_IDX` were added after it without the extension process, and `LOAD_LOCAL_FIELD`,
> `JUMP_IF_LOCAL_NE_CONST` and `ENTER` through it (#969, 5.17.0, stable since 5.19.0).
> Zero provisional opcodes. `BYTECODE_VERSION = 5`.
>
> Post-freeze additions require a version bump and a FREEZE_PROPOSAL.md amendment.
> The authoritative reference is `docs/runtime/BYTECODE_REFERENCE.md` in the repo.

## Executive Summary

Nodus compiles source to bytecode executed by a stack-based virtual machine. The compiler (`compiler.py`) lowers AST nodes to tuple instructions, the optimizer (`optimizer.py`) rewrites bytecode without changing semantics, and the VM dispatch loop (`vm.py`) executes the optimized instruction stream.

The instruction set is **frozen at v1.0**: as of 6.1.0, 52 active stable opcodes, `BYTECODE_VERSION = 5`.

## VM Model

- **Stack model** — primary operand stack for expression evaluation; most binary ops pop two values and push one result; statement expressions discarded with `POP`
- **Variable storage** — globals in `self.globals`; function locals in `Frame.locals_array` (slot-indexed) and `Frame.locals` (name dict)
- **Name lookup** — checks locals first, then globals
- **Dispatch** — dict dispatch table built once at `VM.__init__` via `_build_dispatch_table()`. Adding an opcode requires a `_op_<name>` method and an entry in `_build_dispatch_table()`.

The dict dispatch table replaced the previous `if/elif` chain in v0.7, yielding a **~33% throughput improvement** (388ms → 260ms on compute-heavy benchmarks).

## BYTECODE_VERSION History

| Version | Nodus Version | Change |
|---|---|---|
| 1 | 0.4.x | Initial bytecode versioning |
| 2 | 0.8.0 | `LOAD_LOCAL_IDX` / `STORE_LOCAL_IDX` / `FRAME_SIZE` added |
| 3 | v1.0 (pre-freeze) | `LOAD_LOCAL` removed; compiler fallbacks replaced with asserts |
| 4 | v1.0 | `FINALLY_END` added; handler stack extended to 4-tuple |
| 5 | 5.17.0 | `LOAD_LOCAL_FIELD`, `JUMP_IF_LOCAL_NE_CONST`, `ENTER` added (#969); `MOD` and `RESET_LOCAL_IDX` had been added under 4 without a bump |

## Complete Opcode Table

| Opcode | Category | Stack Effect | Description |
|---|---|---|---|
| `PUSH_CONST` | constants | `→ v` | Push literal constant |
| `LOAD` | variable | `→ value` | Load variable by name (module-qualified) |
| `LOAD_LOCAL_IDX` | variable (fast) | `→ value` | Slot-indexed local variable read |
| `STORE_LOCAL_IDX` | variable (fast) | `value →` | Slot-indexed local variable write |
| `RESET_LOCAL_IDX` | variable (fast) | (none) | Give a slot a fresh binding (per-iteration closure capture); added after the freeze |
| `LOAD_LOCAL_FIELD` | variable (fast) | `→ value` | Fused `LOAD_LOCAL_IDX; LOAD_FIELD` (optimizer only, #969) |
| `LOAD_UPVALUE` | closure | `→ value` | Read captured upvalue |
| `STORE` | variable | `v →` | Store variable by name |
| `STORE_UPVALUE` | closure | `v →` | Write captured upvalue |
| `STORE_ARG` | calls | `arg →` | Bind positional argument to parameter |
| `FRAME_SIZE` | frame setup | (none) | Pre-allocate locals array for function frame |
| `ENTER` | frame setup | `args →` | Fused `FRAME_SIZE` plus each `STORE_ARG` of a function prologue (optimizer only, #969) |
| `POP` | housekeeping | `v →` | Discard top value |
| `ADD` | arithmetic | `a, b → a+b` | Addition / string concatenation |
| `SUB` | arithmetic | `a, b → a-b` | Subtraction |
| `MUL` | arithmetic | `a, b → a*b` | Multiplication |
| `DIV` | arithmetic | `a, b → a/b` | Division |
| `MOD` | arithmetic | `a, b → a%b` | Remainder (`%`); added after the freeze |
| `NEG` | arithmetic | `v → -v` | Unary negation |
| `EQ` | comparison | `a, b → bool` | `==` |
| `NE` | comparison | `a, b → bool` | `!=` |
| `LT` | comparison | `a, b → bool` | `<` |
| `GT` | comparison | `a, b → bool` | `>` |
| `LE` | comparison | `a, b → bool` | `<=` |
| `GE` | comparison | `a, b → bool` | `>=` |
| `TO_BOOL` | logical | `v → bool` | Normalize to boolean (used in `&&`/`\|\|`) |
| `NOT` | logical | `v → bool` | Logical NOT (`!`) |
| `JUMP` | control | (none) | Unconditional jump to absolute IP |
| `JUMP_IF_FALSE` | control | `cond →` | Jump if falsey |
| `JUMP_IF_TRUE` | control | `cond →` | Jump if truthy |
| `JUMP_IF_LOCAL_NE_CONST` | control | (none) | Fused `LOAD_LOCAL_IDX; PUSH_CONST; EQ; JUMP_IF_FALSE` (optimizer only, #969) |
| `HALT` | control | — | Terminate VM execution |
| `GET_ITER` | iteration | `iterable → iter` | Obtain iterator |
| `ITER_NEXT` | iteration | `iter → value` | Advance iterator; jump to end if done |
| `SETUP_TRY` | exceptions | (none) | Push exception handler; operands: `handler_ip [finally_ip]` |
| `POP_TRY` | exceptions | (none) | Pop exception handler; redirect to finally if set |
| `FINALLY_END` | exceptions | (none) | Complete finally block; execute deferred return if pending |
| `THROW` | exceptions | `err →` | Raise runtime error; jump to handler |
| `BUILD_LIST` | collections | `items[n] → list` | Construct list literal |
| `BUILD_MAP` | collections | `k1,v1,... → map` | Construct map literal |
| `BUILD_RECORD` | records | `k1,v1,... → record` | Construct record literal |
| `BUILD_MODULE` | module | `k1,v1,... → module_record` | Construct runtime module object |
| `INDEX` | collections | `seq, idx → value` | Indexing read |
| `INDEX_SET` | mutation | `seq, idx, v → v` | Indexing write |
| `LOAD_FIELD` | records | `rec → value` | Record field access |
| `STORE_FIELD` | records | `rec, v → v` | Record field assignment |
| `CALL` | calls | args consumed; return pushed | Named function call (user and builtin) |
| `CALL_VALUE` | calls | args consumed; return pushed | Closure call via value |
| `CALL_METHOD` | records/calls | args consumed; return pushed | Method call with implicit self |
| `MAKE_CLOSURE` | closures | `→ closure` | Create closure value |
| `RETURN` | calls | return value → caller | Function return |
| `YIELD` | coroutines | yielded → resumer | Suspend coroutine; pass value to resumer |

## Opcode Families

**Value loading:** `PUSH_CONST`, `LOAD`, `LOAD_LOCAL_IDX`, `LOAD_UPVALUE`, `TO_BOOL`, `NOT`

**Storage:** `STORE`, `STORE_LOCAL_IDX`, `STORE_ARG`, `STORE_UPVALUE`, `POP`

**Branching:** `JUMP`, `JUMP_IF_FALSE`, `JUMP_IF_TRUE`, `HALT`

**Iteration:** `GET_ITER`, `ITER_NEXT`

**Function calls:** `CALL`, `CALL_VALUE`, `CALL_METHOD`, `RETURN`, `STORE_ARG`, `YIELD`, `MAKE_CLOSURE`, `FRAME_SIZE`

**Exceptions:** `SETUP_TRY`, `POP_TRY`, `FINALLY_END`, `THROW`

**Arithmetic/comparison:** `ADD`, `SUB`, `MUL`, `DIV`, `NEG`, `EQ`, `NE`, `LT`, `GT`, `LE`, `GE`

**Collections:** `BUILD_LIST`, `BUILD_MAP`, `BUILD_RECORD`, `BUILD_MODULE`, `INDEX`, `INDEX_SET`, `LOAD_FIELD`, `STORE_FIELD`

## Compiler-to-VM Mapping

Selected lowering patterns:

```
let x = expr          → expr... ; STORE x
a + b * c             → load a ; load b ; load c ; MUL ; ADD
if/else               → cond... ; JUMP_IF_FALSE else ; then ; JUMP end ; else
while                 → loop: cond... ; JUMP_IF_FALSE end ; body ; JUMP loop
for name in list      → list ; GET_ITER ; loop: ITER_NEXT end ; STORE name ; body ; JUMP loop
[a, b, c]             → a ; b ; c ; BUILD_LIST 3
{k: v}                → "k" ; v ; BUILD_MAP 1
record { k: v }       → "k" ; v ; BUILD_RECORD 1
rec.field             → rec ; LOAD_FIELD field
rec.field = v         → rec ; v ; STORE_FIELD field
rec.method(args)      → rec ; args... ; CALL_METHOD method, argc
fn add(a, b) {...}    → function body at fixed address ; prologue: STORE_ARG b ; STORE_ARG a
add(x, y)             → x ; y ; CALL add, 2
let f = fn(x) {...}   → MAKE_CLOSURE name ; STORE f
f(x)                  → f ; x ; CALL_VALUE 1
try/catch/finally     → SETUP_TRY handler finally ; body ; POP_TRY ; handler ; JUMP finally ; finally ; FINALLY_END
throw expr            → expr ; THROW
yield expr            → expr ; YIELD
```

## Exception Opcode Details

### SETUP_TRY
- Operands: `handler_ip` (required), `finally_ip` (optional, `0` = no finally)
- Effect: Pushes 4-tuple `(handler_ip, finally_ip, stack_depth, frame_depth)` onto the handler stack

### POP_TRY
- On normal exit: pops handler; if `finally_ip != 0`, redirects execution to the finally block

### FINALLY_END
- Completes the finally block
- If a deferred `RETURN` is pending (from `RETURN` executing while a finally-bearing handler was active), executes the return now

### THROW
- Pops error value from stack
- String values become `err.message`; non-string values preserved as `err.payload` with `err.kind = "thrown"`
- Jumps to nearest handler; if none, propagates with stack trace

## Local Variable Access

Function-local variables use **slot-indexed** access:

1. `FRAME_SIZE n` — emitted first in every function; pre-allocates `frame.locals_array = [None] * n`
2. `STORE_ARG` — syncs parameters to both `frame.locals` and `frame.locals_array`
3. `STORE_LOCAL_IDX slot` — writes a local variable by slot index
4. `LOAD_LOCAL_IDX slot` — reads a local variable by slot index

This bypasses dictionary hash lookups for all function-local accesses.

## Closures

Captured variables are boxed in `Cell` objects:
- `MAKE_CLOSURE name` — creates a closure value capturing upvalue cells
- `LOAD_UPVALUE i` — reads `closure.upvalues[i].value`
- `STORE_UPVALUE i` — writes `closure.upvalues[i].value`

Closures are invoked with `CALL_VALUE argc` (not `CALL name`).

## Optimization Pipeline

The optimizer runs after bytecode generation and before execution. Passes include:

- **Constant folding** — evaluates constant expressions at compile time
- **Unreachable instruction removal** — removes dead code after unconditional jumps
- **Jump-target simplification** — collapses chains of jumps
- **Constant canonicalization** — deduplicates constant values
- **Trivial stack cleanup** — removes `PUSH_CONST` immediately followed by `POP`

Disable with: `nodus run --no-opt script.nd`

## Bytecode Cache

Compiled bytecode is cached in `.nodus/cache/` as `.ndsc` files using `marshal` encoding with an `NDSC` magic header and SHA-256 source integrity check. The VM validates `BYTECODE_VERSION` when loading cached files; version mismatches invalidate the cache and trigger recompilation.

## Removed Opcodes

### LOAD_LOCAL (Removed in v1.0)

- **Deprecated in:** v0.8.0
- **Removed in:** v1.0
- **Replaced by:** `LOAD_LOCAL_IDX`
- **Reason:** Name-keyed local variable access replaced by slot-indexed access (`LOAD_LOCAL_IDX`). The compiler now always emits `LOAD_LOCAL_IDX` for function-local variables. The `_op_load_local` VM handler was replaced with a `RuntimeError` tombstone.

Any bytecode containing `LOAD_LOCAL` will raise:
```
RuntimeError: LOAD_LOCAL opcode encountered — recompile your source.
```

**Migration:** Recompile any source cached with `BYTECODE_VERSION = 2`. The version bump invalidates caches automatically.

## Post-Freeze Extension Process

To add an opcode after v1.0:
1. Amend `docs/governance/FREEZE_PROPOSAL.md` with the proposal
2. Implement `_op_<name>` in `vm.py`
3. Add entry to `_build_dispatch_table()`
4. Bump `BYTECODE_VERSION`
5. Update this reference

See [[Contributing]] for implementation guidance.
