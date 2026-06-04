# Workflows and Task Graphs

Nodus includes a built-in orchestration layer for multi-step execution with dependency tracking, persistent state, and checkpoint/resume. There are three levels:

1. **Task Graphs** — low-level; explicit `task()` and `graph()` calls
2. **Workflows** — DSL sugar over task graphs; named steps with `after` dependencies
3. **Goals** — semantic variant of workflows with `action` primitives for tool/agent dispatch

## Task Graphs

A task graph builds a dependency DAG from `task()` nodes and executes them with the scheduler respecting dependencies.

```nd
let A = task(fn() { return 2 })
let B = task(fn() { return 3 }, A)       // depends on A
let C = task(fn() { return 5 }, [A, B])  // depends on A and B

let result = run_graph([A, B, C])
print(result)
```

### Task Options

```nd
let step = task(fn() {
    throw "fail"
}, {
    "deps": [prev_task],
    "retries": 3,
    "retry_delay_ms": 100,
    "timeout_ms": 5000,
    "cache": true,
    "cache_key": "my-step",
    "worker": "gpu",
    "worker_timeout_ms": 10000
})
```

| Option | Description |
|---|---|
| `deps` | List of dependency task nodes |
| `retries` | Max retry attempts after first failure |
| `retry_delay_ms` | Delay between retries (uses scheduler timer) |
| `timeout_ms` | Max execution time for this task |
| `cache` | Cache result across `run_graph` calls |
| `cache_key` | Custom cache key string |
| `worker` | Target a specific worker capability |
| `worker_timeout_ms` | Timeout waiting for a capable worker |

### Planning Without Executing

```nd
let plan = plan_graph([A, B, C])
print(plan.nodes)
print(plan.edges)
print(plan.levels)
print(plan.parallel_groups)
```

## Workflow DSL

Workflows declare steps with `after` dependencies. Dependency names become function parameters inside the step body.

```nd
workflow publish_article {
    state topic = "AI SEO"
    state draft = nil

    step research {
        checkpoint "after_research"
        return topic + " research"
    }

    step outline after research {
        return research + " outline"
    }

    step draft after outline {
        draft = outline + " draft"
        checkpoint "after_draft"
        return draft
    }
}

let result = run_workflow(publish_article)
print(result["steps"]["research"])
print(result["state"]["draft"])
```

### Workflow Syntax

- `workflow <name> { ... }` — defines a reusable workflow value
- `step <name> { ... }` — a task node
- `step <name> after a, b { ... }` — step with dependencies; `a` and `b` are injected as parameters inside the step body
- `state <name> = <expr>` — durable, per-workflow-execution state variable
- `checkpoint "label"` — records a checkpoint inside a step

### Step Options

```nd
step fetch with { timeout_ms: 5000, retries: 2, worker: "io" } {
    return read_file("data.json")
}
```

Supported options: `timeout_ms`, `retries`, `retry_delay_ms`, `cache`, `cache_key`, `worker`, `worker_timeout_ms`

### Running Workflows

```nd
let result = run_workflow(my_workflow)
let plan   = plan_workflow(my_workflow)
let resumed = resume_workflow(graph_id)
let from_checkpoint = resume_workflow(graph_id, "after_research")
```

### Workflow Result Shape

`run_workflow()` returns a **map** — use bracket notation for all field access.

```nd
let r = run_workflow(my_workflow)
print(r["graph_id"])
print(r["steps"]["research"])
print(r["state"]["draft"])
print(r["failed"])

// Check for cyclic dependency or missing task error:
if (type(r) == "error") {
    print(r["kind"])    // "workflow_error"
}
```

The raw shape:

```nd
{
    "graph_id": "g_abc123",
    "tasks": { "task_1": 2, "task_2": 3 },
    "steps": { "research": "...", "outline": "..." },
    "state": { "topic": "AI SEO", "draft": "..." },
    "checkpoints": [{ "label": "after_research", "step": "research" }],
    "failed": []
}
```

## Goal DSL

Goals are a semantic variant of workflows designed for AI-native pipelines with `action` primitives.

```nd
goal publish_article {
    state topic = "AI SEO"

    step research {
        action tool "nodus_check" with {
            code: "print(1 + 1)",
            filename: "inline.nd"
        }
    }

    step summarize after research {
        action agent "summarize" with {
            input: research
        }
    }

    step store after summarize {
        action memory_put "article_summary" summarize
    }
}

let result = run_goal(publish_article)
```

### Action Primitives

Actions are only valid inside workflow/goal steps:

| Action | Maps to |
|---|---|
| `action tool "name" with { ... }` | `tool_call(name, args)` |
| `action agent "name" with { ... }` | `agent_call(name, payload)` |
| `action memory_put "key" expr` | `memory_put(key, value)` |
| `action memory_get "key"` | `memory_get(key)` |
| `action emit "event" with { ... }` | `emit(event, payload)` |

The last action expression in a step is automatically returned as the step result.

## Persistence and Checkpoints

Workflow and goal runs persist state to `.nodus/graphs/<graph_id>.json`. The snapshot includes:
- Task statuses and outputs
- Workflow state variables
- Checkpoint history
- Scheduler queue state

Snapshots are written atomically (temp file → fsync → rename) and are crash-resistant.

### Resume After Restart

```nd
let result = run_workflow(my_workflow)
let graph_id = result.graph_id

// later, after restart:
let resumed = resume_workflow(graph_id)

// resume from a specific checkpoint label:
let from_ckpt = resume_workflow(graph_id, "after_research")
```

`resume_workflow(graph_id, checkpoint)` rolls back the checkpointed step and all downstream steps to `pending`, then resumes. Completed upstream tasks are preserved.

### Checkpoint Introspection

```nd
let checkpoints = workflow_checkpoints(graph_id)
print(current_workflow_id())    // inside a running step
print(workflow_state())         // inside a running step
```

## CLI Commands

```bash
# Workflows
nodus workflow run script.nd [--workflow <name>]
nodus workflow plan script.nd [--workflow <name>]
nodus workflow resume <graph_id> [--checkpoint <label>] [--project-root <path>]
nodus workflow list [--project-root <path>]
nodus workflow cleanup [--project-root <path> --retention-seconds N --force]

# Goals
nodus goal run script.nd [--goal <name>]
nodus goal plan script.nd [--goal <name>]
nodus goal resume <graph_id> [--checkpoint <label>]
```

## Distributed Workers

Tasks can be dispatched to remote workers:

```bash
nodus serve --port 7331
nodus worker --host localhost --port 7331
```

Workers register with capability tags (e.g. `"cpu"`, `"gpu"`, `"io"`). Tasks specify `worker: "gpu"` to target a specific capability. Workers that stop heartbeating have their in-flight tasks requeued automatically.

## Task States

| State | Meaning |
|---|---|
| `"pending"` | Not yet started |
| `"running"` | Currently executing |
| `"completed"` | Successfully finished |
| `"failed"` | Failed after all retries |
| `"retrying"` | Waiting for retry |

## Workflow Memory vs Workflow State

- **`state` variables** — durable per-workflow execution state; managed by the workflow runtime; persisted with the graph
- **`memory.*` / `std:memory`** — shared runtime key-value store outside workflow state; process-local or session-local in server mode

Keep these distinct when designing workflows.
