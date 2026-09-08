# Syntax Reference

Complete reference for Nodus v5.12 syntax. Nodus source files use the `.nd` extension.

## Literals

```nd
// Numbers -- floats by default
42
3.14
-7

// Integers -- append i suffix
42i
0i
-5i

// Booleans
true
false

// Strings (double-quoted)
"hello"
"tab:\t newline:\n null:\0"
"hex: \x41"          // → "A"
"unicode: \u03B1"    // → "α"

// String interpolation -- embed any expression
let name = "World"
print("Hello, \(name)!")        // "Hello, World!"
print("2 + 2 = \(2 + 2)")       // "2 + 2 = 4"

// Nil
nil
```

String escape sequences: `\\`, `\"`, `\n`, `\t`, `\r`, `\0`, `\xHH` (two hex digits), `\uXXXX` (four hex digits). Malformed escapes are a `LangSyntaxError`. To embed a literal `\(` in a string write `\\(`.

## Comments

```nd
// single-line comment
```

## Variables

```nd
let x = 42                  // declare and assign
let name: string = "Nodus"  // with optional type annotation
x = 100                     // reassign

// destructuring
let [a, b] = [1, 2]
let {name, age} = record { name: "Alice", age: 30 }
```

## Operators

| Operator | Description |
|---|---|
| `+` `-` `*` `/` | Arithmetic (also `+` for string concatenation) |
| `==` `!=` | Equality |
| `<` `>` `<=` `>=` | Comparison |
| `&&` | Logical AND (short-circuits, returns bool) |
| `\|\|` | Logical OR (short-circuits, returns bool) |
| `!` | Logical NOT |
| `-x` | Unary negation |

Truthiness: `nil` is falsey; `false` is falsey; everything else is truthy.

## Collections

### Lists

```nd
let nums = [1, 2, 3]
let first = nums[0]         // index read
nums[0] = 99                // index write
let count = len(nums)
```

### Maps

```nd
let m = { "key": "value", "count": 42 }
let v = m["key"]
m["key"] = "updated"
```

### Records

```nd
let person = record { name: "Alice", age: 30 }
print(person.name)          // field access
person.age = 31             // field assignment

// record with methods
let counter = record {
    value: 0,
    increment: fn(self) {
        self.value = self.value + 1
    }
}
counter.increment()
print(counter.value)         // 1
```

## Control Flow

### if / else

```nd
if (x > 0) {
    print("positive")
} else if (x == 0) {
    print("zero")
} else {
    print("negative")
}
```

### while

```nd
let i = 0
while (i < 10) {
    print(i)
    i = i + 1
}
```

### C-style for

```nd
for (let i = 0; i < 5; i = i + 1) {
    print(i)
}
```

### for-in (foreach)

```nd
let nums = [1, 2, 3]
for n in nums {
    print(n)
}
```

### break / continue

*v4.1.0+.* Valid in every loop form.

```nd
for n in [1, 2, 3, 4, 5] {
    if (n == 2) { continue }
    if (n == 4) { break }
    print(n)
}
```

Compile-time error outside a loop, or when crossing a `try`/`catch`/`finally`
boundary.

### match

*v4.1.0+.* An expression. Arms compare with `==`, first match wins, `_` must be
last. Value matching only — no destructuring.

```nd
let code = 404i
let label = match code {
    200i => "ok",
    404i => "not found",
    _ => "unknown",
}
print(label)     // not found
```

See [[Control Flow]] for full details and the iterator protocol.

## Functions

```nd
// named function
fn add(a, b) {
    return a + b
}

// with type annotations
fn greet(name: string) -> string {
    return "hello " + name
}

// anonymous function
let square = fn(x) { return x * x }

// recursive
fn factorial(n) {
    if (n <= 1) { return 1 }
    return n * factorial(n - 1)
}

// bare return (returns nil)
fn log(msg) {
    print(msg)
    return
}
```

See [[Functions]] for closures, upvalues, and higher-order patterns.

## Imports and Exports

```nd
// import entire module
import "lib/math.nd"

// named imports
import { add, sub } from "lib/math.nd"

// namespace import
import "lib/math.nd" as math
math.add(1, 2)

// stdlib import
import "std:strings"
import { repeat } from "std:strings"

// package import (from .nodus/modules/)
import "mypackage:utils"
```

```nd
// exports
export let pi = 3.14159
export fn add(a, b) { return a + b }
export { add, sub }

// re-export from another module
export { add } from "./math.nd"
```

See [[Modules and Imports]] for full resolution rules.

## Error Handling

```nd
try {
    let data = read_file("config.json")
    return data
} catch err {
    print(err.message)   // human-readable message
    print(err.kind)      // "name", "type", "index", "thrown", etc.
    print(err.payload)   // original value if throw used non-string
} finally {
    print("always runs")
}

// throw a string
throw "something went wrong"

// throw a structured value
throw record { code: 404, reason: "not found" }
// caught as: err.kind = "thrown", err.payload.code = 404
```

See [[Error Handling]] for all five exit paths.

## Coroutines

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
print(coroutine_status(c))  // "suspended"
```

See [[Coroutines and Channels]].

## Channels

```nd
let ch = channel()
send(ch, "hello")
let msg = recv(ch)   // "hello"
close(ch)
```

## Workflows

```nd
workflow build {
    state version = "1.0.0"

    step compile {
        print("compiling " + version)
        return 0
    }

    step test after compile {
        return compile + 1
    }

    step package after test with { retries: 2 } {
        checkpoint "after-package"
        return test
    }
}

run_workflow(build)
```

See [[Workflows and Task Graphs]].

## Type Annotations (Optional)

```nd
let count: int = 0
let name: string = "Nodus"

fn add(a: int, b: int) -> int {
    return a + b
}
```

Annotations are checked by `nodus check` only. They do not affect runtime behavior.

Supported type names: `int`, `float`, `string`, `bool`, `list`, `record`, `function`, `any`.

## Built-in Functions Reference

| Function | Description |
|---|---|
| `print(x)` | Print value to stdout |
| `input(prompt)` | Read a line from stdin |
| `str(x)` | Convert to string |
| `len(x)` | Length of list/map/string |
| `type(x)` | Type name as string |
| `keys(map)` | List of map keys |
| `values(map)` | List of map values |
| `clock()` | Current time (seconds) |
| `read_file(path)` | Read file contents |
| `write_file(path, content)` | Write file |
| `append_file(path, content)` | Append to file |
| `exists(path)` | Path exists check |
| `mkdir(path)` | Create directory |

See [[Standard Library]] for `std:` module functions.

## Error Types

| Kind | Trigger |
|---|---|
| `"name"` | Undefined variable |
| `"type"` | Type mismatch |
| `"index"` | List index out of range |
| `"key"` | Map key not found |
| `"thrown"` | `throw <non-string>` |
| `"sandbox"` | Sandbox limit exceeded |

## Stack Traces

Runtime errors include a compact stack trace:

```
Index error at examples/data.nd:42:9: List index out of range: 9
Stack trace:
  at process_data (examples/data.nd:42:9)
  called from main (scripts/run.nd:10:5)
```
