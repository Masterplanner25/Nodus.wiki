# Coroutines and Channels

> **Status:** Mostly Stable — promoted from Experimental in v4.0.5.

Nodus implements a cooperative, single-threaded concurrency model. Coroutines yield control voluntarily; the scheduler runs them in round-robin order via `run_loop()`.

## Coroutines

### Creating and Resuming

```nd
fn counter() {
    let i = 0
    while (true) {
        yield i
        i = i + 1
    }
}

let c = coroutine(counter)
print(resume(c))    // 0
print(resume(c))    // 1
print(resume(c))    // 2
```

`coroutine(fn)` wraps a zero-argument function. `resume(c)` runs it until the next `yield` and returns the yielded value. When the function returns, the coroutine finishes.

### Coroutine Status

```nd
let c = coroutine(counter)
print(coroutine_status(c))    // "created"
resume(c)
print(coroutine_status(c))    // "suspended"
```

| Status | Meaning |
|---|---|
| `"created"` | Not yet resumed |
| `"running"` | Currently executing (visible only to nested calls) |
| `"suspended"` | Paused at a `yield` |
| `"finished"` | Returned or threw |

Resuming a `running` or `finished` coroutine is a runtime error.

### Spawning on the Event Loop

```nd
fn task_a() {
    print("A: start")
    yield nil
    print("A: end")
}

fn task_b() {
    print("B: start")
    yield nil
    print("B: end")
}

spawn(coroutine(task_a))
spawn(coroutine(task_b))
run_loop()
// Output (interleaved by scheduler):
//   A: start
//   B: start
//   A: end
//   B: end
```

`spawn(c)` schedules a coroutine on the event loop. `run_loop()` drives the scheduler until no runnable coroutines or timers remain.

`spawn` returns the coroutine, which is the handle: `wait(task)` runs the loop
until that task finishes and returns its value, and `cancel(task)` stops it and
returns `true`. Nothing is joined or cancelled for you: a spawned task is not
tied to the scope that spawned it.

```nd
fn work(n) {
    sleep(10)
    return n * 2i
}
fn forever() {
    while (true) { sleep(10) }
}
let t = spawn(coroutine(fn() { return work(21i) }))
let f = spawn(coroutine(forever))
print(wait(t))      // 42
print(cancel(f))    // true
```

## Durable Coroutines (5.16.0, Experimental)

A coroutine lives in its process. `durable_spawn(key, fn, args)` runs a function
as a coroutine backed by a run record in the workflow store, and each
`checkpoint "label"` it reaches is written down before it goes on. If the process
dies, running the program again with the same key resumes after the last
checkpoint: the work before it does not run again.

```nd
fn worker(n) {
    print("fetching \(n)")
    checkpoint "fetched"
    print("uploading")
    return n * 2i
}
durable_spawn("job-1", worker, [21i])
run_loop()
```

```
$ NODUS_WORKFLOW_STORE_BACKEND=sqlite nodus run job.nd
fetching 21
uploading
$ NODUS_WORKFLOW_STORE_BACKEND=sqlite nodus run job.nd
$
```

The second run prints nothing: a finished key does nothing. Had the first run
died after `checkpoint "fetched"`, the second would have printed only
`uploading`.

- **At-least-once between checkpoints.** Work after the last checkpoint runs
  again after a crash, so make it safe to repeat.
- **Needs a store whose claims are exclusive across processes:** SQLite, the
  default since 6.0.0, so there is nothing to set up. Under
  `NODUS_WORKFLOW_STORE_BACKEND=local` (the JSON store) `durable_spawn` refuses
  and says so.
- **The entry must be a named top-level function with no captured variables,**
  and `args` must be plain data. They are copied, and the coroutine sees the
  stored copy. The same key with different arguments is refused.
- **A checkpoint inside a `for` loop over a list keeps its place,** and
  deadlines carry across the restart.
- **From outside:** `nodus workflow cancel --key <key>` stops one, and `nodus
  workflow sweep` (or a server's sweeper) resumes unfinished ones.

`checkpoint` outside a step and outside a durable coroutine fails, with a message
naming `durable_spawn`. Full guide:
[durable-coroutines.md](https://github.com/Masterplanner25/Nodus/blob/main/docs/guide/durable-coroutines.md).

### sleep

```nd
import "std:async" as async

fn delayed_task() {
    print("waiting...")
    async.sleep(100)    // suspend for 100ms
    print("done")
}

spawn(coroutine(delayed_task))
run_loop()
```

## Channels

Channels are first-class values for passing data between coroutines.

```nd
let ch = channel()

fn producer() {
    send(ch, "hello")
    send(ch, "world")
    close(ch)
}

fn consumer() {
    let msg = recv(ch)
    while (msg != nil) {
        print(msg)
        msg = recv(ch)
    }
}

spawn(coroutine(producer))
spawn(coroutine(consumer))
run_loop()
```

### Channel Operations

| Operation | Description |
|---|---|
| `channel()` | Create a new channel |
| `send(ch, value)` | Enqueue value, or wake a waiting receiver |
| `recv(ch)` | Dequeue and return next value; blocks if empty |
| `close(ch)` | Stop future sends; `recv` returns `nil` on empty closed channel |

When `close(ch)` is called, any coroutines blocked in `recv(ch)` are woken and receive `nil`. Only coroutines in `"suspended"` state are eligible.

## std:async Helpers

```nd
import "std:async" as async

// Run all tasks concurrently
async.parallel([task_fn_1, task_fn_2, task_fn_3])

// Run tasks sequentially via event loop
async.series([step1, step2, step3])

// Create a worker pool
let jobs = async.worker_pool(fn(job) {
    print("processing: " + str(job))
}, 4)    // 4 workers

send(jobs, "job-1")
send(jobs, "job-2")

// Create a pipeline
let pipeline = async.pipeline([
    fn(x) { return x * 2 },
    fn(x) { return x + 1 }
])
send(pipeline.input, 5)
let result = recv(pipeline.output)    // 11
```

### std:async Functions

| Function | Description |
|---|---|
| `async.sleep(ms)` | Suspend current coroutine for `ms` milliseconds |
| `async.parallel(tasks)` | Spawn all tasks and run the event loop |
| `async.series(tasks)` | Run tasks sequentially |
| `async.queue()` | Return a new channel |
| `async.worker_pool(worker, count)` | Return a jobs channel serviced by `count` workers |
| `async.pipeline(stages)` | Return `{input, output}` channels connected by stage functions |

## Scheduler

The scheduler is cooperative and uses round-robin execution with a per-task instruction budget (`TASK_STEP_BUDGET`). This ensures fairness — no single coroutine can starve others indefinitely.

Inspect the scheduler at runtime:

```nd
import "std:runtime" as rt
print(rt.scheduler())    // counters and queue sizes
print(rt.tasks())        // list of tracked coroutine tasks
```

## Task Graphs

For structured concurrent execution with dependencies, retries, and persistence, use [[Workflows and Task Graphs]] instead of raw coroutines.

## Absolute-Time Scheduling

*Added in v5.11.0.*

`sleep(ms)` waits **for a duration**. `sleep_until(instant)` waits **to an
instant**. In any loop with a period, prefer the absolute form: a relative sleep
adds whatever the body cost to every iteration, and the drift compounds.

Measured over five iterations of 30 ms of work: **650 ms** with `sleep`, **500
ms** against fixed instants.

```nd
import "std:runtime" as rt

spawn(coroutine(fn() {
    let deadline = rt.time_ms() + 30i
    sleep_until(deadline)
    print("woke")
}))
run_loop()
```

```
woke
```

> **The deadline is on the scheduler's clock**, which `runtime.time_ms()` reads.
> Not `clock()`, which is epoch *seconds*, and not `std:time`, which is wall
> clock. Mixing them is not approximate, it is meaningless.
>
> Both are coroutine operations. Calling `sleep_until` at top level raises
> *"sleep(ms) outside coroutine"* — wrap it in `spawn(coroutine(fn() { ... }))`
> and call `run_loop()`.
>
> A deadline already in the past **yields once** rather than returning
> immediately, so an overdue loop cannot starve its siblings.

### `spawn_after(ms, fn)`

Defers a spawn. The function takes no arguments.

```nd
spawn_after(20i, fn() { print("deferred") })
run_loop()
```

```
deferred
```

### `std:loop`

Wraps both, and is written in Nodus with no host code — read it as the worked
example. It exports `now`, `deadline`, `at`, `run_after`, `every` and `until`.

```nd
import "std:loop" as loop

spawn(coroutine(fn() {
    let ticks = loop.every(20i, 3i, fn(i) { print("tick") })
    print("ran " + str(ticks) + " times")
}))
run_loop()
```

```
tick
tick
tick
ran 3 times
```

`loop.every(period_ms, count, body)` runs `body(i)` on a fixed period.
`loop.until(instant, period_ms, body)` runs until an instant and returns the
number of iterations.

> **It is `run_after`, not `after`.** `after` is a reserved word, so
> `loop.after(...)` does not parse. Every *contextual* keyword tried — `each`,
> `over`, `when`, `state`, `until` — is a legal field name; only the reserved
> one is out.

## Built-in Coroutine/Channel Functions

| Function | Description |
|---|---|
| `coroutine(fn)` | Create a coroutine from a function |
| `resume(c)` | Resume a suspended coroutine |
| `coroutine_status(c)` | Return status string |
| `spawn(c)` | Schedule coroutine on event loop; returns it as the task handle |
| `wait(task)` | Run until the task finishes; return its value |
| `cancel(task)` | Stop the task; returns `true` |
| `durable_spawn(key, fn, args)` | Run `fn(args...)` as a durable coroutine (5.16.0, Experimental) |
| `run_loop()` | Run scheduler until empty |
| `sleep(ms)` | Suspend current coroutine |
| `channel()` | Create a channel |
| `send(ch, value)` | Send value to channel |
| `recv(ch)` | Receive value from channel |
| `close(ch)` | Close a channel |
