# Type System

Nodus is dynamically typed. Type annotations are optional and intended for tooling — they do not change runtime behavior.

## Runtime Value Types

Every Nodus value has a runtime type inspectable with `type(x)`:

| Type | Examples | `type()` result |
|---|---|---|
| Float | `42`, `3.14`, `-7` | `"number"` |
| Integer | `42i`, `0i` | `"int"` |
| Boolean | `true`, `false` | `"bool"` |
| String | `"hello"` | `"string"` |
| Nil | `nil` | `"nil"` |
| List | `[1, 2, 3]` | `"list"` |
| Map | `{"key": "val"}` | `"map"` |
| Record | `record { name: "Alice" }` | `"record"` |
| Function | `fn(x) { return x }` | `"function"` |
| Error | err records from stdlib | `"error"` |
| Module | imported namespace | `"module"` |

Integer literals use the `i` suffix: `42i`, `0i`. Plain numeric literals like `42` are floats.

`std:runtime.typeof(value)` returns more granular numeric types: `"int"` vs `"float"`.

## Type Annotations

Annotations are written with `:` after a name:

```nd
let count: int = 0
let name: string = "Nodus"
let items: list = []
let flag: bool = true
```

Function parameter and return type annotations:

```nd
fn add(a: int, b: int) -> int {
    return a + b
}

fn greet(name: string) -> string {
    return "hello " + name
}
```

Supported annotation names:

| Annotation | Meaning |
|---|---|
| `int` | Integer number |
| `float` | Floating-point number |
| `string` | String value |
| `bool` | Boolean |
| `list` | List value |
| `record` | Record value |
| `function` | Function/closure value |
| `any` | Unconstrained (no check) |

## Static Analysis

Run `nodus check` to analyze a file without executing it:

```bash
nodus check script.nd
```

This validates:
- Syntax errors
- Import/export resolution
- Undefined variable references
- Type annotation mismatches (annotated code only)

Programs without annotations continue to run as before — unannotated code produces no type warnings.

## Truthiness

Nodus uses Python-like truthiness rules:

| Value | Truthy? |
|---|---|
| `nil` | falsey |
| `false` | falsey |
| `0` | falsey |
| `""` | falsey |
| `[]` | falsey |
| `{}` | falsey |
| Everything else | truthy |

## Type Reflection at Runtime

```nd
import "std:runtime" as rt

let x = 42
print(type(x))          // "number"
print(rt.typeof(x))     // "int"

fn double(n) { return n * 2 }
print(rt.fn_name(double))    // "double"
print(rt.fn_arity(double))   // 1

let r = record { x: 1, y: 2 }
print(rt.fields(r))          // ["x", "y"]
print(rt.has(r, "x"))        // true
```

## The Iterator Protocol

Custom iterables implement two record methods:

```nd
let counter = record {
    n: 0,
    max: 3,
    __iter__: fn(self) { return self },
    __next__: fn(self) {
        if (self.n >= self.max) { return nil }
        let val = self.n
        self.n = self.n + 1
        return val
    }
}

for x in counter {
    print(x)    // 0, 1, 2
}
```

- `__iter__(self)` should return `self` (or a list)
- `__next__(self)` returns the next value, or `nil` to signal completion
- Lists are iterable by default

## Notes

- The type system is **experimental** — the annotation syntax is stable but the analysis depth in `nodus check` and the LSP may evolve
- Type annotations never generate runtime errors on their own; only `nodus check` and the LSP consume them
- No type inference across module boundaries in the current tooling

See [[Syntax Reference]] for annotation syntax, and [[LSP and Editor Support]] for real-time type checking in editors.
