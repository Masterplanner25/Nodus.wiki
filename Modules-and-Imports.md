# Modules and Imports

## Import Forms

```nd
// import entire module (all exported names as namespace)
import "lib/math.nd"

// named imports
import { add, sub } from "lib/math.nd"

// namespace alias
import "lib/math.nd" as math
math.add(1, 2)
math.sub(5, 3)

// stdlib import
import "std:strings"
import { repeat, join } from "std:strings"

// package import (installed via nodus install)
import "mypackage:utils"
import { parse } from "mypackage:utils"
```

## Export Forms

```nd
// export a binding
export let pi = 3.14159

// export a function
export fn add(a, b) { return a + b }

// export an existing name
let helper = fn(x) { return x * 2 }
export { helper }

// re-export from another module
export { add } from "./math.nd"
```

## Module Visibility Rules

If a module uses **any** `export` declaration, **only** the explicitly exported names are visible to importers. Private names cannot be accessed from outside.

```nd
// math.nd
let secret = 10          // private — not accessible from importers
export fn add(a, b) { return a + b }

// main.nd
import { add } from "math.nd"
print(add(1, 2))    // works
print(secret)       // error: name not exported
```

Modules with **no** `export` declarations export all top-level `let`/`fn`/assignment names (legacy compatibility mode).

## Import Resolution Order

When you `import "path"`, Nodus resolves in this order:

1. `path.nd`
2. `path/index.nd`

`.tl` files are not resolved since 6.0.0, and importing one by name is an
import error asking for the rename to `.nd`.

For `import "std:strings"` — resolves to the built-in `std/strings.nd`.

For `import "package:module"` — resolves under `.nodus/modules/package/module.nd` (installed by `nodus install`).

## Path Types

| Prefix | Resolves from |
|---|---|
| `std:name` | Built-in stdlib (`std/`) |
| `package:module` | Installed package (`.nodus/modules/package/`) |
| `./` or `../` | Relative to the importing file |
| No prefix | From the project root |

**Project root precedence:** `--project-root <path>` flag > `NODUS_PROJECT_ROOT` env var > directory of the entry script.

## Live Bindings

Named imports and namespace aliases are **live bindings** — they reflect the current exported value, not a copied snapshot at import time.

```nd
// counter.nd
export let count = 0
export fn increment() { count = count + 1 }

// main.nd
import { count, increment } from "counter.nd"
print(count)        // 0
increment()
print(count)        // 1  ← live binding updated
```

Similarly, `mod.name` reads the current exported value:

```nd
import "counter.nd" as c
c.increment()
print(c.count)    // reflects the updated value
```

## Module Execution and Caching

Each module executes **once per run** regardless of how many times it is imported. The module object is cached by resolved path and shared across all importers.

## Cyclic Imports

Cyclic imports are detected and reported as `LangSyntaxError`. They are not supported.

## Import Depth Limit

The import chain depth is limited to 100 levels by default. Override with `NODUS_MAX_IMPORT_DEPTH`. Exceeding the limit raises `LangSyntaxError` rather than a Python `RecursionError`.

## Module Namespace at Runtime

A namespace import (`import "mod.nd" as mod`) produces a runtime module object. You can inspect it:

```nd
import "std:runtime" as rt
import "std:strings" as str_mod

print(rt.module_fields(str_mod))    // ["upper", "lower", "trim", ...]
print(rt.has(str_mod, "repeat"))    // true
```

## Re-Exports

```nd
// api.nd — re-export a name from another module
export { add } from "./math.nd"

// importers can now use:
import { add } from "api.nd"
```

Re-exported names must already be exported by the target module. Re-exports do not grant access to private names.

## Project with External Dependencies

See [[Package Manager]] for the full `nodus.toml`/`nodus.lock` workflow.

```nd
// after running: nodus install
import "utils:strings"
import { parse } from "json_lib:parser"
```

## Bytecode Compilation and Caching

- Compiled module bytecode is cached in `.nodus/cache/` as `.ndsc` files
- `nodus cache clear` removes all cached files
- The module dependency graph is persisted in `.nodus/deps.json` for incremental compilation
- `nodus deps` prints the dependency graph
