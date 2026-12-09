# Debugger

Nodus exposes two debugging entrypoints built on the same underlying runtime debugger:

- `nodus debug <script.nd>` — built-in interactive CLI debugger
- `nodus dap` — Debug Adapter Protocol server for IDE clients

Both entrypoints use the same runtime debugger hooks in `src/nodus/runtime/debugger.py`. There is no duplicated stepping or breakpoint logic.

## Interactive Debugger

```bash
nodus debug script.nd
```

The debugger starts paused before the program's first instruction. Its imports load first,
so an imported module's top-level code has already run at that point.

### Commands

| Command | Description |
|---|---|
| `break <line>` | Set breakpoint at line in the current file |
| `break <file>:<line>` | Set breakpoint at line in a specific file |
| `run` / `continue` | Resume execution until next breakpoint or end |
| `step` | Pause after the next VM instruction |
| `next` | Step over function calls; pause when control returns to the current frame |
| `out` / `stepout` | Continue until the current function returns |
| `print <variable>` | Print current value of a variable |
| `locals` | Show current frame locals (or top-level globals if not in a function) |
| `stack` | Show call stack with line information |
| `quit` | Exit the debugger |

### Example Session

```
$ nodus debug workflow.nd
(nodusdb) break workflow.nd:12
Breakpoint set at workflow.nd:12
(nodusdb) run
Paused at workflow.nd:12
(nodusdb) locals
user_id = "alice"
config = { "env": "production" }
(nodusdb) print user_id
"alice"
(nodusdb) step
Paused at workflow.nd:13
(nodusdb) stack
  at fetch_user (workflow.nd:12)
  called from main (workflow.nd:45)
(nodusdb) continue
```

### Notes

- Breakpoints are line-based and module-aware
- Pauses use compiler-provided source location metadata
- `locals` shows function arguments and locals when inside a function frame; shows top-level globals otherwise

## Debug Adapter Protocol (DAP)

```bash
nodus dap
```

The DAP adapter communicates over stdio using standard `Content-Length` framing on stdin/stdout.

### Supported Requests

| Request | Description |
|---|---|
| `initialize` | Initialize the adapter |
| `launch` | Load a script for debugging; it waits at its first line |
| `configurationDone` | Start the script (since 6.5.0) |
| `disconnect` | End the debug session |
| `setBreakpoints` | Set source-line breakpoints |
| `continue` | Resume execution |
| `pause` | Pause execution |
| `next` | Step over |
| `stepIn` | Step into function call |
| `stepOut` | Step out of current function |
| `stackTrace` | Get current call stack |
| `scopes` | Get variable scopes for a frame |
| `variables` | Get variables in a scope |

### Launch Arguments

```json
{
    "program": "/path/to/script.nd",
    "projectRoot": "/path/to/project",
    "stopOnEntry": false
}
```

- `program` — required; path to the `.nd` file to debug
- `projectRoot` — optional; used for import resolution
- `stopOnEntry` — optional; `true` pauses on the script's first line (reason `entry`)

The adapter follows the standard handshake: `launch` loads the script (imports included),
the client sends its breakpoints, and `configurationDone` starts it, running to the first
breakpoint. `initialize` reports `supportsConfigurationDoneRequest: true`, so VS Code sends
`configurationDone` itself. A script that does not compile, or whose import cannot be
found, fails the `launch` request.

Through 6.4.0 every launch paused at entry, so VS Code stopped on line 1 before the first
breakpoint ([#1176](https://github.com/Masterplanner25/Nodus/issues/1176)), and any script
with an import failed with `Undefined variable`
([#1179](https://github.com/Masterplanner25/Nodus/issues/1179)).

### Data Exposed to Editors

- **Breakpoints** — mapped by source path and line number
- **Stack traces** — from VM/runtime debugger frame information with function names, file paths, and line numbers
- **Variables** — function arguments and locals as name/value pairs
- **Output** — script stdout and stderr forwarded as DAP `output` events

### VS Code Configuration

Add to `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "nodus",
      "request": "launch",
      "name": "Debug Nodus Script",
      "program": "${file}"
    }
  ]
}
```

For clients that support direct stdio adapter configuration:

```json
{
  "command": "nodus",
  "args": ["dap"]
}
```

## Trace Mode (Without Breakpoints)

For quick debugging without the interactive debugger:

```bash
nodus run script.nd --trace                      # print each executed instruction
nodus run script.nd --trace --trace-limit 50     # limit to first 50 instructions
nodus run script.nd --trace-events               # print runtime event stream
nodus run script.nd --trace-json --trace-file trace.json  # machine-readable events
nodus run script.nd --trace-scheduler            # scheduler-level tracing
nodus run script.nd --dump-bytecode              # print compiled bytecode then run
nodus dis script.nd                              # compile and print bytecode only
nodus dis script.nd --loc                        # include source locations
```

## Profiler

```bash
nodus profile script.nd
```

The profiler reports:
- Opcode counts
- Function timing
- Runtime metrics for scheduler and task execution

## Current Limitations

- The DAP adapter is single-session and single-threaded
- Variable inspection is shallow — values are rendered to strings and are not yet expandable in the DAP protocol
- Exception stop events and richer launch/attach flows are not implemented in the DAP adapter

## See Also

- [[LSP and Editor Support]] — real-time diagnostics and completions in editors
- [[Bytecode Reference]] — opcode-level reference for understanding trace output
