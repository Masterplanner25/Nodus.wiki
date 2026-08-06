# Control Flow

## if / else if / else

```nd
if (x > 0) {
    print("positive")
} else if (x == 0) {
    print("zero")
} else {
    print("negative")
}
```

The condition must be wrapped in parentheses. Braces are required for all branches.

## while

```nd
let i = 0
while (i < 10) {
    print(i)
    i = i + 1
}
```

## C-style for

```nd
for (let i = 0; i < 5; i = i + 1) {
    print(i)
}
```

The C-style `for` is lowered by the parser to a `while` loop. The init clause can be a `let` declaration or an assignment.

## for-in (foreach iteration)

```nd
let fruits = ["apple", "banana", "cherry"]
for fruit in fruits {
    print(fruit)
}
```

Works with lists by default. Records can implement the iterator protocol to be iterable.

## break / continue

*Added in v4.1.0 (#309).* Both work in every loop form — `while`, C-style
`for`, and `for … in`. `break` exits the innermost loop; `continue` skips to
the next iteration.

```nd
let i = 0
while (i < 10) {
    i = i + 1
    if (i == 3) { continue }
    if (i == 6) { break }
    print(i)
}
```

```
1.0
2.0
4.0
5.0
```

In a C-style `for`, `continue` still runs the increment clause, matching C
semantics:

```nd
for (let j = 0; j < 5; j = j + 1) {
    if (j == 1) { continue }
    if (j == 3) { break }
    print("for: " + str(j))
}
```

```
for: 0.0
for: 2.0
```

Two compile-time errors:

- `break` or `continue` outside any loop — `'break' outside a loop`.
- Either statement jumping out across a `try`/`catch`/`finally` boundary —
  `'break' cannot cross a try/catch/finally boundary`. A loop entirely *inside*
  a `try` is fine; it is escaping the handler that is rejected, because that
  would strand the runtime's exception-handler stack.

Breaking out of a `for … in` pops the live iterator, so code after the loop
runs on a clean stack. No new opcodes were added; `BYTECODE_VERSION` is
unchanged.

## match (value dispatch)

*Added in v4.1.0 (#308).* `match` is an **expression**, so it can be a `let`
right-hand side, a `return` value, a call argument, or nested inside another
`match`.

```nd
fn http_label(code) {
    return match code {
        200i => "ok",
        404i => "not found",
        500i => "server error",
        _ => "unknown",
    }
}

print(http_label(404i))
print(http_label(302i))
```

```
not found
unknown
```

Rules:

- Arms are compared with `==`, and the first match wins.
- `_` is the catch-all and must be the last arm.
- A scrutinee matching no arm with no `_` present raises at runtime.
- **Value matching only** — there is no destructuring or binding of matched
  parts yet, which is why the surface is Mostly Stable rather than Stable.

An arm body is an expression, a `{ … }` block whose final expression is the
arm's value, or a bare `throw` / `return`:

```nd
let size = match "m" {
    "s" => { let base = 10i; base },
    "m" => { let base = 20i; base },
    _ => 0i,
}
print(size)
```

```
20
```

Prefer `match` over a stacked `if`/`else if` chain wherever every branch tests
the same value against constants.

## Iteration Protocol

Records can define `__iter__` and `__next__` to be usable in `for ... in` loops:

```nd
let range = record {
    i: 0,
    n: 5,
    __iter__: fn(self) { return self },
    __next__: fn(self) {
        if (self.i >= self.n) { return nil }
        let v = self.i
        self.i = self.i + 1
        return v
    }
}

for x in range {
    print(x)    // 0 1 2 3 4
}
```

- `__iter__(self)` — called once at loop start; should return a record with `__next__`, or a list
- `__next__(self)` — called each iteration; return `nil` to end the loop
- A runtime error is raised if the value is not iterable

## Logical Operators and Short-Circuit

`&&` and `||` short-circuit and always produce boolean values:

```nd
let safe = x != nil && x > 0    // false if x is nil (right side skipped)
let result = value || "default"  // true if value is truthy
```

## Truthiness

- Falsey: `nil`, `false`, `0`, `""`, `[]`, `{}`
- Everything else is truthy

## try / catch / finally

See [[Error Handling]] for the complete reference including all five exit paths.

## throw

```nd
throw "something went wrong"

throw record { code: 404, reason: "not found" }
```

`throw` can be used anywhere in a function body. If uncaught, the error propagates up the call stack with a full stack trace.

## yield (inside coroutines)

```nd
fn gen() {
    yield 1
    yield 2
    yield 3
}

let c = coroutine(gen)
print(resume(c))    // 1
print(resume(c))    // 2
print(resume(c))    // 3
```

`yield` is only valid inside a function that has been wrapped in `coroutine()` and resumed. See [[Coroutines and Channels]].

## Compiler Lowering Notes

The Nodus compiler lowers control flow constructs to a small set of jump opcodes:

| Construct | Opcodes emitted |
|---|---|
| `if/else` | `JUMP_IF_FALSE`, `JUMP` |
| `while` | `JUMP_IF_FALSE`, `JUMP` |
| `for (init; cond; inc)` | Lowered to `while` by the parser |
| `for name in iterable` | `GET_ITER`, `ITER_NEXT`, `JUMP` |
| `&&` | `JUMP_IF_FALSE`, `TO_BOOL` |
| `\|\|` | `JUMP_IF_TRUE`, `TO_BOOL` |

See [[Bytecode Reference]] for the complete opcode descriptions.
