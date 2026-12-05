# Nodus

> **v6.2.0 — stable on PyPI** ([migrating from 5.x](https://github.com/Masterplanner25/Nodus/blob/main/docs/migration/v6.0-staged-flips.md)). `pip install nodus-lang` · the full [companion ecosystem](https://github.com/Masterplanner25/Nodus/blob/main/docs/ecosystem/README.md) is live: `pip install nodus-sdk[agent,sql,fastapi]`

Nodus is a lightweight, practical scripting language implemented in Python. It targets automation, orchestration, AI agent pipelines, and embedding use cases with a clean module system, a compact standard library, a cooperative coroutine scheduler, a workflow/task-graph DSL, and a suite of AI-native primitives. The full pipeline runs from source to a bytecode-compiled stack VM in a single `pip install`.

**What makes Nodus distinctive:**
- **Coroutines and channels** built into the language - spawn tasks, send/receive on channels, run cooperative loops
- **Workflow and goal DSL** - declare multi-step task graphs with dependencies, persistent state, and checkpoint/resume
- **AI-native primitives** - `std:tool` (MCP-compatible tool registry), `std:identity` (trace IDs), `std:effects` (exactly-once semantics), `std:memory` (namespaced KV), `std:retry`, `std:circuit_breaker`
- **Embeddable Python runtime** - drop `NodusRuntime` into any Python application; register host functions, sandbox execution, and receive structured results
- **String interpolation** - `"\(expr)"` embeds any expression inline in a string literal
- **First-class tooling** - deterministic formatter, AST viewer, bytecode disassembler, interactive debugger, DAP adapter, LSP server, and test framework all ship with the language

**Install:**
```bash
pip install nodus-lang
```

**Hello World:**
```nd
fn greet(name) {
    return "hello " + name
}
print(greet("Nodus"))
```
```bash
nodus run hello.nd
```

---

## Navigation

### Getting Started
| Page | Description |
|---|---|
| [[Getting Started]] | Installation, REPL, first program, first project |
| [[Language Overview]] | What Nodus is and is not; design philosophy |

### Language Reference
| Page | Description |
|---|---|
| [[Syntax Reference]] | All literals, operators, statements, expressions |
| [[Type System]] | Type annotations, static checking, type names |
| [[Control Flow]] | if, while, for, foreach |
| [[Functions]] | Functions, closures, upvalues, recursion |
| [[Modules and Imports]] | Module system, import/export syntax, resolution rules |
| [[Error Handling]] | try/catch/finally, throw, error record fields |
| [[Coroutines and Channels]] | Coroutine model, channels, scheduler |
| [[Workflows and Task Graphs]] | Workflow DSL, goals, task graphs, persistence |
| [[Standard Library]] | All `std:` modules and their functions |

### Tooling
| Page | Description |
|---|---|
| [[Package Manager]] | nodus.toml, install, publish, registries |
| [[Debugger]] | Interactive debugger and DAP adapter |
| [[LSP and Editor Support]] | Language server, VS Code setup |
| [[Performance Guide]] | Profiler, sandbox limits, optimization tips |
| [[Using Claude Code]] | Claude-specific Nodus skill and project template |
| [[Using Codex]] | Codex-specific skill folder and AGENTS.md template |

### Embedding
| Page | Description |
|---|---|
| [[Embedding API]] | NodusRuntime, host functions, sandbox config |
| [[Bytecode Reference]] | All 52 stable opcodes (frozen at v1.0, five added since) |

### Project
| Page | Description |
|---|---|
| [[Contributing]] | Development setup, tests, adding builtins |
| [[Changelog]] | Version history |
| [[Roadmap]] | What's next |
| [[Security]] | Security policy and reporting |