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

### Advancing a parked run, and rejecting one

A run parked at `workflow_wait` is advanced by a **payload**, and replayed by a
**checkpoint plus a payload**. The checkpoint argument is what distinguishes the
two:

```nd
// approve: satisfy the wait, run the rest of the flow
let done = resume_workflow(graph_id, {"approved": true})

// reject: replay from the checkpoint with feedback, then park again
let again = resume_workflow(graph_id, "before_draft", {"feedback": "too formal"})
```

On the reject form the replayed step reads the feedback through
`workflow_resume_payload()`, and post-wait steps do **not** run — so a
side-effecting `publish` cannot fire on a rejection. The run returns to
`waiting`, ready for the next review.

`resume_workflow(graph_id, "before_draft")` — a checkpoint with *no* payload — is
refused, because a rollback re-enters the waiting step, which waits again, so
nothing would change. A checkpoint the run has not reached yet, or a typo, fails
with `Checkpoint not found`.

> **Before v5.15.0 the reject form was refused** (v5.5.0–v5.14.0), on the stated
> grounds that the payload would be discarded. It was not — it reached the
> replayed step; what it did not do was satisfy the wait. On those versions the
> workaround is two calls: satisfy the wait with a payload every post-wait step
> checks and no-ops on, then roll back. Note that this runs all of them, which is
> why it is a workaround rather than the recipe.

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

## Fan-Out with `each`

*Added in v5.6.0.*

A step can run once per item of an upstream step's result. The loop variable is
named in the declaration and bound in the body.

```nd
workflow crawl {
    step discover { return ["/a", "/b", "/c"] }
    step fetch each page in discover { return "fetched " + page }
}
print(run_workflow(crawl)["steps"]["discover"])
```

```
["/a", "/b", "/c"]
```

The fan-out is part of the graph, so `nodus graph` shows it and the runtime
schedules the branches independently.

---

## Conditional Steps with `when`

A step can carry a predicate that decides whether it runs at all. The predicate
is `reached("label")` — a `checkpoint` emitted by an upstream step body — not an
arbitrary expression over state.

```nd
workflow review_flow {
    step review { checkpoint "approved"; return "looks good" }
    step ship after review when reached("approved") { return "shipped" }
}
print(run_workflow(review_flow)["steps"]["ship"])
```

```
shipped
```

Negation works: `when !reached("approved")` is how you write the other branch.
A step whose guard is false is recorded as `skipped`, which is one of the three
states a dependency can reach mid-run — so a downstream `with { on: [...] }`
can join on it.

---

## Barrier State Cells

*Added in v5.11.0.*

`with { barrier: true }` makes every step that **reads** a cell wait for every
step that **writes** it, inferred from the bodies. Writing `step d after b, c`
says the same thing today and goes stale the moment a fourth writer is added.

```nd
workflow build {
    state artifacts = [] with { barrier: true, merge: "append" }

    step compile { artifacts += ["app.bin"]; return "ok" }
    step assets  { artifacts += ["style.css"]; return "ok" }

    step package { return "packaging " + str(len(artifacts)) + " artifact(s)" }
}
print(run_workflow(build)["steps"]["package"])
```

```
packaging 2 artifact(s)
```

`package` names neither writer and still runs after both.

> **Writers must write unconditionally.** A write inside an `if`, a loop or a
> `match` arm, or in a step carrying `when`, is **refused at declaration** — a
> reader waiting for a writer that may never write would wait forever.
>
> The inferred edges are **ordering, not data**. A barrier reader's body stays
> zero-parameter, unlike `after`, which binds one parameter per dependency.

Composes with `merge:`, as above.

---

## Compensation with `compensates`

A step can declare the undo path for another step, so work that already
succeeded can be reversed when a run ends failed.

```nd
workflow booking {
    step reserve { return "seat-12" }
    step release compensates reserve { return "released" }
    step charge after reserve { return "charged" }
}
print(run_workflow(booking)["steps"]["charge"])
```

```
charged
```

`release` does not run on the happy path — it is the compensation registered
against `reserve`.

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

### `goal … over …` — a stopping condition

*Added in v5.0.0 (#409).* The form above declares its own steps. This one wraps
an existing **workflow** and re-runs it until a predicate holds.

```nd
workflow tune {
    state score = 0i

    step measure {
        checkpoint "measured"
        score = 7i
        if (score >= 5i) { checkpoint "good_enough" }
        return score
    }
}

goal reach_quality over tune {
    until reached("good_enough")
    budget { max_iterations: 5, deadline_ms: 30000 }
}

let r = run_goal(reach_quality)
print("satisfied=" + str(r["goal_satisfied"]))
```

```
satisfied=true
```

The result map gains `goal_satisfied` and `iterations`.

`reached("label")` refers to a `checkpoint "label"` inside a step body. **A label
no step emits is a compile error**, not a silent never-satisfied loop — so
`nodus check` catches the typo.

> **Every pass re-runs the workflow from its declared state.** A `state` block is
> re-initialised on each iteration, folded cells included, so a counter
> incremented in a step reads `0` again on the next pass and a goal cannot make
> progress *through workflow state*. Progress has to come from something the
> workflow observes rather than something it stores.
>
> **At least one checkpoint must be unconditional.** If every `checkpoint` in the
> wrapped workflow sits inside an `if`, the goal is refused at compile time: a
> pass that does not satisfy the goal would record nothing to resume the next
> pass from. The error says exactly that and asks for a waypoint at statement
> level — `checkpoint "measured"` above is that waypoint.

A goal that exhausts its budget returns an **error record**, not a result map, so
index the result only after checking `type(r)`.

Five contextual keywords come with this form — `over`, `until`, `budget`,
`reached`, `retry`. Contextual, so they remain usable as identifiers.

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

# Store migration (v5.10.0)
nodus workflow migrate-store --to sqlite [--dry-run]
```

### The default store is SQLite since 6.0.0

`SQLiteWorkflowStore` is the default. **Runs recorded in the JSON store are not
visible to a SQLite one**, so with no backend configured, a JSON store holding
runs SQLite lacks makes the default store refuse to open, naming them, rather
than hiding a parked run. Migrate:

```bash
nodus workflow migrate-store --to sqlite
```

Non-destructive, supports `--dry-run`, it preserves a parked run's wait, and the
refusal does not stop it. Setting `NODUS_WORKFLOW_STORE_BACKEND=local` keeps the
JSON store.

> `nodus workflow cleanup` has **no** `--dry-run`. Passing one used to be
> accepted and ignored while the deletion proceeded; since v5.12.0 an undeclared
> flag is refused, so the command exits 1 and touches nothing. To preview, count
> first and compare after.

### Seeing what breaks at the next major

```bash
nodus check --staged
```

Reports what in a project hits a change staged for the next major, read from
source. Since 6.0.0 nothing is staged: every 6.0.0 change landed, and plain
`nodus check` now reports what those scans found, as an error where the scan is
exact and a warning where the run decides. Since 6.0.1 the register targets
7.0.0, so `--staged` reads `Staged for 7.0.0` and lists nothing yet. On 5.21.0,
`--staged` is the way to see what 6.0.0 will break before upgrading.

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
