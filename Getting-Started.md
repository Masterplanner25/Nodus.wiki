# Getting Started

> **v6.0.0 — stable on PyPI.** 6.0.0 is a major: upgrading from 5.x, read the [migration guide](https://github.com/Masterplanner25/Nodus/blob/main/docs/migration/v6.0-staged-flips.md) first. Core language syntax, the VM execution model, and the `NodusRuntime` embedding API are stable and published.
>
> **If you are embedding:** v5.0.0 made an embedded runtime deny subprocess, network and environment access by default. See [Embedding API](Embedding-API).

## Prerequisites

- Python 3.10+ on your `PATH`

## Installation

Install from PyPI:

```bash
pip install nodus-lang
```

Verify the install:

```bash
nodus --version
```

## Hello World

Create `hello.nd`:

```nd
fn greet(name) {
    return "hello " + name
}

print(greet("Nodus"))
```

Run it:

```bash
nodus run hello.nd
```

## The REPL

Start the interactive REPL:

```bash
python -m nodus.tooling.repl
```

The REPL supports:
- Multiline input for brace-delimited blocks (type `{` and the REPL prompts with `...`)
- Persistent history via `~/.nodus_history` when Python `readline` is available
- Inspection commands:

```
> :help              list REPL commands
> :ast 1 + 2 * 3     print parsed AST
> :dis 1 + 2         print compiled bytecode
> :type [1, 2, 3]    print inferred type
> :quit              exit
```

Example session:

```
> fn add(a, b) {
...   return a + b
... }
> add(3, 4)
7
> :type add
function
```

## Running Files

```bash
nodus run script.nd                        # execute
nodus check script.nd                      # validate (no execution)
nodus fmt script.nd                        # format in place
nodus fmt script.nd --check                # CI formatting check
nodus ast script.nd                        # print AST
nodus dis script.nd                        # print bytecode
```

## Your First Multi-File Project

A simple Nodus project:

```
myproject/
  main.nd
  math.nd
  utils/
    index.nd
```

`math.nd` - exports reusable functions:

```nd
export fn square(x) {
    return x * x
}

export fn sum_list(nums) {
    let total = 0
    for n in nums {
        total = total + n
    }
    return total
}
```

`utils/index.nd` - a package folder with `index.nd` as the entrypoint:

```nd
import { repeat } from "std:strings"

export fn format_result(label, value) {
    return repeat("-", 2) + " " + label + ": " + str(value)
}
```

`main.nd` - the entrypoint:

```nd
import { sum_list, square } from "./math.nd"
import { format_result } from "./utils"
import { join } from "std:strings"

let nums = [1, 2, 3, 4, 5]
print(format_result("sum", sum_list(nums)))
print(format_result("square(4)", square(4)))
```

Run it:

```bash
nodus run myproject/main.nd
```

Key import rules:
- Relative imports start with `./` or `../`
- `import "./utils"` resolves to `utils/index.nd` when there is no `utils.nd`
- `import "std:strings"` loads from the built-in stdlib

## Suggested Daily Workflow

```bash
nodus fmt script.nd      # 1. format
nodus check script.nd    # 2. validate
nodus run script.nd      # 3. run
```

## AI Assistant Setup

- [[Using Claude Code]] - install the Claude skill and CLAUDE.md template
- [[Using Codex]] - install the Codex skill folder and AGENTS.md template

## Next Steps

- [[Language Overview]] - what kind of language Nodus is
- [[Syntax Reference]] - complete syntax reference
- [[Modules and Imports]] - the full module system
- [[Error Handling]] - try/catch/finally
- [[Package Manager]] - external dependencies