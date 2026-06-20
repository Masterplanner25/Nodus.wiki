# LSP and Editor Support

Nodus ships a Language Server Protocol implementation for editor integration.

```bash
nodus lsp
```

The server communicates over stdio using standard JSON-RPC with `Content-Length` framing.

## Capabilities

| Capability | Support |
|---|---|
| `textDocument/didOpen` | ✅ |
| `textDocument/didChange` | ✅ |
| `textDocument/publishDiagnostics` | ✅ |
| `textDocument/completion` | ✅ |
| `textDocument/hover` | ✅ |
| `textDocument/definition` | ✅ |
| `initialize` / `shutdown` / `exit` | ✅ |

## Diagnostics

Diagnostics are published via `textDocument/publishDiagnostics`. Each diagnostic includes:

- `message` — error or warning text
- `severity` — error or warning
- `source` — `"nodus"`
- `file`, `line`, `column` — source location
- `relatedInformation` — optional additional context

### Diagnostic Categories

| Category | Severity |
|---|---|
| Syntax errors | Error |
| Import/export resolution errors | Error |
| Undefined variable errors | Error |
| Undefined import errors | Error |
| Invalid module member errors | Error |
| Unused variables | Warning |
| Shadowed variables | Warning |
| Unreachable code | Warning |

Warnings are editor-only — they do not change runtime execution semantics.

### Cross-Module Diagnostics

The LSP server is dependency-aware:

- Opening or editing a module analyzes that module **plus all reachable imported modules**
- Syntax or import failures in imported modules are published to the imported file URI directly
- Dependent modules are re-analyzed when one of their dependencies changes

### Incremental Updates

`textDocument/didChange` uses the module dependency graph (`.nodus/deps.json`) to limit work. The server refreshes:

- The changed module
- Reverse dependents from the dependency graph
- Imported modules needed to validate the affected modules

Diagnostics are cleared automatically (by publishing an empty list) when a previously reported issue is fixed.

## Completions

Completion suggestions include:

- Nodus language keywords
- Local variables in scope
- Function names
- Imported module aliases and their exported symbols

## Hover

Hover shows:

- Variable types (inferred from annotations or simple expressions)
- Function signatures
- Module names for import aliases

## Go-to-Definition

Definition lookup supports:

- Local variables and function names
- Imported symbols
- Module members accessed through import aliases (e.g. `math.add`)

## Starting the Server

```bash
nodus lsp
```

The server reads from stdin and writes to stdout using JSON-RPC with `Content-Length` headers.

## VS Code Extension

The official **nodus-vscode** extension provides full IDE support for `.nd` files.
Install it from the VS Code Marketplace by searching for "Nodus" (publisher: `MasterplanInfiniteWeave`), or install a local VSIX during development.

**What the extension provides:**

| Feature | How |
|---------|-----|
| Syntax highlighting | TextMate grammar |
| 23 code snippets | `fn`, `workflow`, `step`, `tryc`, `spawn`, … |
| Diagnostics (squiggles) | `nodus check` fallback + LSP `publishDiagnostics` |
| Run file | `Ctrl+Alt+N` — runs in integrated terminal |
| Format file | Command Palette → Nodus: Format File |
| DAP debugger | `Ctrl+Alt+D` / `F5` — step-through via `nodus dap` |
| Hover docs | variable type and function signature on mouse-over |
| Go to Definition | `F12` — jumps to definition site |
| Completions | `Ctrl+Space` — functions, variables, keywords, stdlib modules |

The LSP features (hover, definition, completions) are powered by `nodus lsp` running
as a subprocess over stdio. The extension starts it automatically when a `.nd` file is opened.

**Key settings:**

| Setting | Default | Description |
|---------|---------|-------------|
| `nodus.executablePath` | `nodus` | Path to the nodus executable |
| `nodus.reuseTerminal` | `false` | Reuse Run terminal between runs |
| `nodus.lspCommand` | `[]` | Override LSP command (array); empty = use `executablePath lsp` |

**Source:** `github.com/Masterplanner25/nodus-vscode`

## Design Notes

- The LSP server reuses the existing lexer, parser, compiler, import resolver, and lightweight type analysis helpers — no duplicated compiler logic
- Open documents are kept in memory and reparsed on each `didOpen` and `didChange`
- Text synchronization is full-document sync (not incremental diff)
- Incremental refresh is dependency-aware but re-parses each affected module rather than diffing AST nodes

## Current Limitations

- Scope analysis is intentionally lightweight; some completions and definitions in deeply nested code may be approximate
- Hover type information is best-effort and does not attempt full semantic inference across module boundaries
- No workspace-wide symbol search

## Debugger Integration

For step-through debugging, see [[Debugger]] — the DAP adapter is a separate process started with `nodus dap`.
