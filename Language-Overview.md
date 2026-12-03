# Language Overview

Nodus is a lightweight, dynamically-typed scripting language implemented in Python. It compiles source files to bytecode executed by a stack-based VM. The design prioritizes clarity over cleverness, inspectability, and practical automation use cases.

## What Kind of Language Nodus Is

- **Dynamically typed** — type annotations are optional and do not change runtime behavior; they feed into `nodus check` static analysis only
- **Bytecode-compiled** — source is lexed, parsed, compiled to bytecode, and executed by a stack VM; the opcode set is frozen (as of 6.1.0: 52 stable opcodes, BYTECODE_VERSION = 5)
- **Coroutines-first** — cooperative scheduling via `coroutine()`, `resume()`, `spawn()`, and `run_loop()` is built into the language core
- **Workflow-aware** — `workflow` and `goal` DSL constructs compile into persistent task graphs with dependency tracking, checkpoints, and resume-after-restart
- **AI-native primitives** — `std:tool` (MCP-compatible tool registry), `std:identity` (trace IDs), `std:effects` (exactly-once semantics), `std:sys` (versioned syscall dispatch), `std:retry`, `std:circuit_breaker`
- **Embeddable** — `NodusRuntime` (stable API since v1.0) lets Python applications run Nodus scripts, register host functions, and configure sandboxes

## Core Design Decisions

| Decision | Rationale |
|---|---|
| Stack VM | Simpler compiler, smaller instruction encoding, easier inspection |
| Dynamic types | Reduces early-stage type-system complexity; annotations available for tooling |
| Compile-time import resolution | Simpler VM; no runtime module loader opcode needed |
| Workflow syntax lowers to task graphs | Separates high-level intent from execution mechanics; enables persistence |
| Tooling first | AST viewer, bytecode disassembler, formatter, debugger, LSP ship with the language |

## What Nodus Is Good For

- **Automation scripts** — small files that orchestrate file I/O, external tools, and data transforms
- **Workflow orchestration** — multi-step pipelines with retries, timeouts, worker targeting, and checkpoint/resume
- **Embedding** — adding a safe, sandboxed scripting layer to Python applications with configurable resource limits
- **AI agent pipelines** — composing tool calls, agent calls, and shared memory via the `std:tools`, `std:agent`, and `std:memory` modules

## What Nodus Is Not

- **Not a systems language** — no memory management, no native code generation; performance ceiling is the Python host
- **Not a web framework** — no HTTP routing, template engine, or ORM
- **Not a general application language** — no GUI toolkit, no OS process model
- **Not a typed language** — type annotations are optional and not enforced at runtime (an unknown type name is a syntax error since 6.0.0)

## Comparison to Similar Languages

| | Nodus | Python (scripts) | Lua (embedded) |
|---|---|---|---|
| **Primary use** | Automation, embedding, workflows | General-purpose scripting | Embedding in C apps |
| **Typed** | Optional annotations | Optional (mypy) | No |
| **Coroutines** | Cooperative, built-in | asyncio (library) | Coroutines (library) |
| **Workflow DSL** | Yes (built-in) | No | No |
| **Embed in** | Python | N/A | C/C++ |
| **VM** | Stack bytecode (Python) | CPython bytecode | Register (C) |
| **Opcode freeze** | v1.0 (frozen) | Stable but evolves | Stable |

## Architecture Pipeline

```
source (.nd)
  → Lexer
  → Parser → AST
  → Module Loader (import resolution)
  → Bytecode Compiler
  → Optimizer (constant folding, dead code, jump simplification)
  → Stack VM
  → Scheduler (cooperative coroutine round-robin)
  → Orchestration / Runtime Services
```

## Key Stability Guarantees

- Core language syntax: **stable**
- Opcode set (as of 6.1.0: 52 opcodes, `BYTECODE_VERSION = 5`): **frozen**; additions go through the extension process (three fused opcodes in 5.17.0, #969)
- `NodusRuntime` embedding API: **stable**
- Module system (live bindings, re-exports, circular detection): **stable**
- `try/catch/finally`: **stable**
- String interpolation (`"\(expr)"`): **stable** (added v3.x)
- Coroutines and channels: **Mostly Stable** (promoted v4.0.5)
- Workflows and goals (`workflow`, `goal`, `step`): **Mostly Stable** (promoted v4.0.5)
- `yield` expression: **Stable** (promoted v4.0.5)
- `break` / `continue`: **Mostly Stable** (added v4.1.0)
- `match` expression: **Mostly Stable** (added v4.1.0) — value matching only; destructuring/binding patterns would extend the surface, so it is not yet Stable
- Static type system: **experimental** (tooling-only)
- AI-native primitives (`std:tool`, `std:identity`, `std:effects`, etc.): **experimental**

## Next Steps

- [[Getting Started]] — install and run your first program
- [[Syntax Reference]] — complete syntax reference
- [[Embedding API]] — embed Nodus in Python
- [[Workflows and Task Graphs]] — the orchestration layer
