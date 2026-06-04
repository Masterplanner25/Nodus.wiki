# Contributing

Thank you for your interest in contributing to Nodus. The project prioritizes clarity, understandable components, stable semantics, deterministic tooling, and incremental evolution.

## Development Setup

**Clone the repository:**

```bash
git clone https://github.com/Masterplanner25/Nodus.git
cd Nodus
```

**Create and activate a virtual environment:**

```bash
python -m venv .venv
# Linux/Mac:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1
```

**Install development dependencies:**

```bash
pip install -r requirements-dev.txt
# or editable install:
pip install -e .
```

## Running Tests

The repo contains a `.venv` with the installed package. Always use `PYTHONPATH` so tests run against the source tree, not the installed package:

```bash
# Linux/Mac
PYTHONPATH="$(pwd)/src" python -m pytest tests/ -v

# Windows PowerShell
$env:PYTHONPATH = "C:/path/to/Nodus/src"
python -m pytest tests/ -v
```

```bash
# single module
python -m pytest tests/test_vm.py -v

# single test by keyword
python -m pytest tests/ -k "test_name" -v
```

All contributions must pass the full test suite.

## Formatting

Format a script:

```bash
nodus fmt script.nd
```

Check formatting without rewriting (CI-friendly):

```bash
nodus fmt script.nd --check
```

Format all examples before pushing:

```bash
find examples/ -name "*.nd" | sort | while read -r f; do
  python nodus.py fmt "$f"
done
```

CI auto-formats `examples/*.nd` and commits back if anything changed. Run the formatter locally before pushing to avoid the automated commit.

## CLI Development Tools

| Command | Description |
|---|---|
| `nodus ast script.nd` | Parse and print AST |
| `nodus dis script.nd` | Compile and disassemble bytecode |
| `nodus check script.nd` | Validate without executing |
| `nodus fmt script.nd` | Format source |
| `nodus run script.nd --trace` | Trace execution |

## Repository Structure

```
src/nodus/
  frontend/         lexer.py, parser.py, ast_nodes.py, visitor.py
  compiler/         compiler.py, optimizer.py
  runtime/          vm.py, task_graph.py, scheduler.py, embedding.py, debugger.py
  orchestration/    workflow_lowering.py
  builtins/         io.py, math.py, coroutine.py, collections.py, nodus_builtins.py
  tooling/          formatter.py, checker.py, repl.py, lsp/, dap/
  services/         runtime_services.py
  std/              strings.nd, collections.nd, json.nd, math.nd, fs.nd, ...

tests/
docs/
examples/
```

## How to Add a Builtin Function

Builtin functions are organized by category under `src/nodus/builtins/`:

| File | Category |
|---|---|
| `io.py` | print, input, filesystem, path |
| `math.py` | numeric / math |
| `coroutine.py` | coroutine, channel, scheduler |
| `collections.py` | list, map, string, JSON |

To add a new builtin:

1. Implement the function in the appropriate category module
2. Call `registry.add(name, arity, fn)` inside that module's `register(vm, registry)` function
3. Add the name to `BUILTIN_NAMES` in `src/nodus/builtins/nodus_builtins.py`

The registry is wired into `VM.__init__` automatically — no changes to `vm.py` are needed.

## How to Add a New Opcode (Post-Freeze Process)

> **The opcode set is frozen at v1.0.** New opcodes require a formal amendment process.

1. Amend `docs/governance/FREEZE_PROPOSAL.md` with a proposal describing the new opcode, rationale, and alternatives considered
2. Implement `_op_<name>(self, operand)` in `src/nodus/runtime/vm.py`
3. Add an entry to `_build_dispatch_table()` in `vm.py`
4. Emit the new opcode from the compiler (`src/nodus/compiler/compiler.py`)
5. Bump `BYTECODE_VERSION` in `src/nodus/runtime/vm.py`
6. Update `docs/runtime/BYTECODE_REFERENCE.md` and [[Bytecode Reference]]
7. Add tests

## Language Feature Changes

Changes to the language syntax must be handled carefully. Before adding a new feature, ask:

- Does this improve clarity or ergonomics?
- Does it complicate the parser or VM?
- Can it be implemented in the stdlib instead?

Required steps for any language change:

1. Update the lexer (if new tokens needed)
2. Update the parser / AST definitions
3. Update the compiler
4. Update the VM (if new opcodes needed — see freeze process above)
5. Update the formatter
6. Update the LSP analyzer / diagnostics
7. Add tests
8. Update `docs/language/LANGUAGE_SPEC.md`

Pull requests missing these updates may be rejected.

## Standard Library Contributions

The standard library should remain small and coherent. Good additions:

- Frequently needed utilities
- Cross-platform abstractions
- Pure functions with no external dependencies

Avoid large frameworks, highly specialized features, or heavy dependencies.

## Backwards Compatibility

Breaking changes should be avoided unless necessary. If a breaking change is required:

- Document it clearly in `CHANGELOG.md`
- Bump the appropriate version number
- Add a migration note to `docs/governance/DEPRECATIONS.md`

## Versioning

Nodus follows Semantic Versioning (`MAJOR.MINOR.PATCH`):

- **MAJOR** — breaking language or API changes
- **MINOR** — new features, backwards compatible
- **PATCH** — bug fixes

## Release Process

1. Update `CHANGELOG.md` with the release entry
2. Bump `version` in `src/nodus/support/version.py` and `pyproject.toml` (keep in sync)
3. Ensure all tests pass: `PYTHONPATH=src python -m pytest tests/ -v`
4. Tag the release: `git tag vX.Y.Z && git push origin vX.Y.Z`
5. Build and upload: `python -m build && python -m twine upload dist/*`

## PR Guidelines

- Fork the repository and create a feature branch: `git checkout -b feature/my-change`
- Keep commits focused and write clear messages
- Add or update tests for any code changes
- Ensure `nodus fmt` and `nodus check` pass on modified examples
- Reference any related issues in the PR description

## Code Style

Nodus Python code follows PEP 8 conventions:

- Clear names over short names
- Small, focused functions
- Avoid deeply nested logic
- Avoid hidden side effects

## Reporting Issues

When reporting a bug, include:

- Nodus version (`nodus --version`)
- Operating system
- Minimal reproducible `.nd` example
- Expected vs actual behavior

## Code of Conduct

Be respectful and constructive. Nodus is an educational and experimental language project intended to promote learning and exploration in language design. The most valuable contributions are improved tests, documentation improvements, bug fixes, and tooling enhancements.
