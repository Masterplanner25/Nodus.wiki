# Coroutines and Channels

> **Status:** Experimental — the coroutine and channel API may evolve in future versions.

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

## Built-in Coroutine/Channel Functions

| Function | Description |
|---|---|
| `coroutine(fn)` | Create a coroutine from a function |
| `resume(c)` | Resume a suspended coroutine |
| `coroutine_status(c)` | Return status string |
| `spawn(c)` | Schedule coroutine on event loop |
| `run_loop()` | Run scheduler until empty |
| `sleep(ms)` | Suspend current coroutine |
| `channel()` | Create a channel |
| `send(ch, value)` | Send value to channel |
| `recv(ch)` | Receive value from channel |
| `close(ch)` | Close a channel |
