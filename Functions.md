# Functions

## Basic Functions

```nd
fn add(a, b) {
    return a + b
}

print(add(3, 4))    // 7
```

Functions are defined with `fn name(params...) { body }`. The `return` statement returns a value; a bare `return` returns `nil`; falling off the end of a function also returns `nil`.

## Type Annotations

Annotations are optional and only used by `nodus check` and the LSP — they do not affect runtime behavior:

```nd
fn add(a: int, b: int) -> int {
    return a + b
}
```

## Anonymous Functions

```nd
let square = fn(x) { return x * x }
print(square(5))    // 25
```

Anonymous functions can be assigned to variables, passed as arguments, and returned from other functions.

## Recursion

```nd
fn factorial(n) {
    if (n <= 1) { return 1 }
    return n * factorial(n - 1)
}

print(factorial(6))    // 720
```

## Closures

Functions can capture variables from their enclosing scope. Captured variables are stored in **upvalues** — shared mutable cells that let the inner function read and write the outer variable:

```nd
fn make_counter() {
    let count = 0
    return fn() {
        count = count + 1
        return count
    }
}

let c = make_counter()
print(c())    // 1
print(c())    // 2
print(c())    // 3
```

Each call to `make_counter()` creates a new independent `count`. Multiple closures from the same call share the same cell:

```nd
fn make_pair() {
    let value = 0
    let get = fn() { return value }
    let set = fn(v) { value = v }
    return record { get: get, set: set }
}

let p = make_pair()
p.set(42)
print(p.get())    // 42
```

## Higher-Order Functions

```nd
import { map, filter, reduce } from "std:collections"

let nums = [1, 2, 3, 4, 5]

let doubled = map(nums, fn(x) { return x * 2 })
print(doubled)    // [2, 4, 6, 8, 10]

let evens = filter(nums, fn(x) { return x % 2 == 0 })
// Note: Nodus uses / for division; % is not in the language core
// Use: x - (x / 2) * 2 for modulo, or std:math helpers

let sum = reduce(nums, fn(acc, x) { return acc + x }, 0)
print(sum)    // 15
```

## Functions as Record Methods

```nd
let rect = record {
    width: 10,
    height: 5,
    area: fn(self) {
        return self.width * self.height
    },
    scale: fn(self, factor) {
        self.width = self.width * factor
        self.height = self.height * factor
    }
}

print(rect.area())    // 50
rect.scale(2)
print(rect.area())    // 200
```

Method calls with `obj.method(args...)` automatically inject `obj` as the first argument (`self`).

## Functions as First-Class Values

Functions are values and can be:
- Stored in variables: `let f = fn(x) { return x }`
- Stored in lists: `let ops = [add, sub, mul]`
- Stored in records: `record { transform: fn(self, x) { return x * 2 } }`
- Passed to functions: `map(nums, fn(x) { return x * 2 })`
- Returned from functions: `return fn(x) { return x + 1 }`

## Calling Closures vs Named Functions

Named functions are called with `CALL name, argc`. Closure values (stored in variables) are called with `CALL_VALUE argc` after loading the variable:

```nd
let double = fn(x) { return x * 2 }
print(double(5))    // calls via CALL_VALUE
```

## std:runtime Function Reflection

```nd
import "std:runtime" as rt

fn greet(name) { return "hi " + name }

print(rt.fn_name(greet))     // "greet"
print(rt.fn_arity(greet))    // 1
print(rt.fn_module(greet))   // module path string
```

## Coroutine Functions

A function becomes a coroutine when wrapped with `coroutine()`:

```nd
fn countdown(n) {
    while (n > 0) {
        yield n
        n = n - 1
    }
}

let c = coroutine(countdown)
resume(c)    // pass initial argument if needed? No — coroutine(fn) wraps a zero-arg or no-initial-arg function
```

The function must already be defined before passing to `coroutine()`. See [[Coroutines and Channels]].
