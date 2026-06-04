# Embedding API

Nodus is designed to function as an embedded automation runtime inside larger Python applications. The `NodusRuntime` class is the stable embedding interface since v1.0.

## Installation

```bash
pip install nodus-lang
```

## Basic Usage

```python
from nodus import NodusRuntime          # canonical import path (v1.0+)
# also works:
# from nodus.runtime.embedding import NodusRuntime

rt = NodusRuntime()
result = rt.run_source('print("hello from Nodus")')
print(result["stdout"])    # "hello from Nodus\n"
```

> **Important — default timeout:** `NodusRuntime()` with no arguments applies a
> **200ms wall-clock deadline**. Any coroutine or workflow that sleeps more than
> 200ms total will be killed. For servers, MCP hosts, or anything with async
> operations, always disable the timeout explicitly:
>
> ```python
> rt = NodusRuntime(timeout_ms=None, max_steps=None)
> ```

## NodusRuntime Constructor

```python
NodusRuntime(
    max_steps=None,
    timeout_ms=None,
    max_stdout_chars=None,
    project_root=None,
    allowed_paths=None,
    allow_input=False,
    max_frames=None,
)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `max_steps` | `int \| None` | `MAX_STEPS` | Max VM instructions per execution. Raises `RuntimeLimitExceeded` when exceeded. `None` = unlimited. |
| `timeout_ms` | `int \| None` | `EXECUTION_TIMEOUT_MS` | Wall-clock timeout in milliseconds. `None` = no timeout. |
| `max_stdout_chars` | `int \| None` | `MAX_STDOUT_CHARS` | Max captured stdout characters. Output beyond this limit is silently truncated. |
| `project_root` | `str \| None` | `None` | Absolute path used by the module loader to resolve non-relative imports. |
| `allowed_paths` | `list[str] \| None` | `None` | Directories the script may access via filesystem builtins. `None` = unrestricted. |
| `allow_input` | `bool` | `False` | Whether `input()` is permitted. When `False`, `input()` raises a sandbox error. |
| `max_frames` | `int \| None` | `None` | Max call stack depth. Prevents runaway recursion. `None` uses the VM hard backstop. |

## Methods

### run_source(code, filename=None)

Execute a Nodus source string. Returns a result dict.

```python
result = rt.run_source("""
let x = 42
print(x * 2)
""")

print(result["ok"])      # True or False
print(result["stdout"])  # "84\n"
print(result["stderr"])  # "" or error message
```

On error, `result["error"]` contains a structured error record.

### run_file(path)

Execute a Nodus source file by path.

```python
result = rt.run_file("/path/to/script.nd")
```

### register_function(name, fn, arity=None)

Register a Python callable as a builtin callable from Nodus scripts. Registered functions are available in every subsequent `run_source` / `run_file` call.

```python
def send_email(addr, body):
    print(f"[host] sending to {addr}")
    return True

rt.register_function("send_email", send_email, arity=2)
```

Arity is inferred from the function signature when not provided explicitly.

### reset()

Reset the runtime state (clears globals, memory, etc.) while retaining registered functions and configuration.

## Host Function Registration Example

```python
from nodus import NodusRuntime

rt = NodusRuntime(
    max_steps=100_000,
    timeout_ms=5000,
)

# Register host functions
def db_query(sql):
    # connect to your database
    return [{"id": 1, "name": "Alice"}]

def log_event(event_name, payload):
    print(f"[event] {event_name}: {payload}")
    return True

rt.register_function("db_query", db_query, arity=1)
rt.register_function("log_event", log_event, arity=2)

# Run a script that calls the host functions
result = rt.run_source("""
let rows = db_query("SELECT * FROM users")
log_event("query_complete", len(rows))
print("Got " + str(len(rows)) + " rows")
""")

print(result["stdout"])
```

## Sandbox Configuration

For untrusted code, configure all relevant limits:

```python
rt = NodusRuntime(
    max_steps=50_000,           # cap instruction count
    timeout_ms=2000,            # 2-second wall clock limit
    max_stdout_chars=10_000,    # cap output size
    allowed_paths=["/data/safe"],  # restrict filesystem access
    allow_input=False,          # disallow input()
    max_frames=100,             # cap call stack depth
)
```

When a limit is exceeded, the VM raises `RuntimeLimitExceeded` (surfaced as `err.kind = "sandbox"` in the result).

### Filesystem Sandboxing

`allowed_paths` restricts these builtins: `read_file`, `write_file`, `append_file`, `mkdir`, `list_dir`, `exists`. Paths outside the allowlist raise a sandbox error.

## Result Dict Structure

```python
{
    "ok": True,          # bool — did the script complete without error?
    "stdout": "...",     # captured stdout string
    "stderr": "...",     # empty string on success
    "error": {           # present only when ok=False
        "message": "...",
        "kind": "name",   # or "type", "sandbox", etc.
        "line": 5,
        "column": 3,
        "path": "script.nd"
    }
}
```

## Complete Working Example

```python
from nodus import NodusRuntime

# Configure the runtime
rt = NodusRuntime(
    project_root="/my/project",
    max_steps=200_000,
    timeout_ms=10_000,
    allowed_paths=["/my/project/data"],
)

# Register host capabilities
def fetch_config(key):
    configs = {"env": "production", "version": "1.0"}
    return configs.get(key)

rt.register_function("fetch_config", fetch_config, arity=1)

# Execute a workflow script
result = rt.run_file("/my/project/workflows/deploy.nd")

if result["ok"]:
    print("Workflow completed")
    print(result["stdout"])
else:
    print("Workflow failed:", result["error"]["message"])
```

## Workflow and Task Graph Integration

The embedding API supports running scripts that contain workflow and goal DSL constructs. The `NodusRuntime` handles the full pipeline internally — tokenize → parse → compile → optimize → execute.

```python
result = rt.run_source("""
workflow build {
    step compile {
        return fetch_config("version")
    }
    step test after compile {
        return compile + "-tested"
    }
}

let r = run_workflow(build)
print(r["steps"]["test"])
""")
```

## Event Integration

Runtime events (tool calls, agent calls, workflow steps, memory operations) are emitted during execution. In the current API, events are accessible from inside scripts via `std:runtime.events()`. Structured event sink subscriptions from the host are planned for a future release.

## API Stability

The `NodusRuntime` embedding API is **stable as of v1.0**:

- Constructor parameters are stable
- `run_source()`, `run_file()`, `register_function()`, `reset()` are stable
- `from nodus import NodusRuntime` is the canonical import path
- `set_trace_id(id)` — set trace ID propagated into all runtime events (v4.0)
- `tool_registry` property — Python-side access to the tool registry (v4.0)

## Low-Level API

`nodus.tooling.loader.run_source()` is available but does not provide sandbox controls or host function registration. Use `NodusRuntime` for all embedding scenarios.

## See Also

- [[Getting Started]] — CLI usage
- [[Workflows and Task Graphs]] — workflow DSL reference
- [[Standard Library]] — available stdlib modules
