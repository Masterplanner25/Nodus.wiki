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
