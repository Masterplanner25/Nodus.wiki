# Security

## Supported Versions

Security fixes are applied to the **latest stable version** only.

| Version | Supported |
|---|---|
| v6.7.x (latest) | ✅ Yes |
| v6.6.x | ⚠️ Upgrade to 6.7.0 if you run `nodus serve`, or programs on several threads (see below) |
| v6.5.x | ⚠️ Upgrade to 6.7.0; it also fixes workflows that dropped steps and reported success |
| v6.4.x | ⚠️ Upgrade to 6.7.0; it also fixes the debugger |
| v6.3.x | ⚠️ Upgrade to 6.4.0 if a guest must not read the host's tools (see below) |
| v6.2.x | ⚠️ Upgrade to 6.3.0 (`nodus_execute` confinement, see below) |
| v6.1.x | ⚠️ Upgrade to 6.3.0; it also carries 6.2.0's import confinement |
| v6.0.x | ⚠️ Upgrade to 6.3.0; it also carries 6.1.0's `nodus serve` fix (see below) |
| v5.x | ⚠️ Upgrade first — 6.0.0 is a major, see the [migration guide](https://github.com/Masterplanner25/Nodus/blob/main/docs/migration/v6.0-staged-flips.md) |
| v4.x and earlier | ❌ No |

> **Any `nodus serve`, or a host running `NodusRuntime` on several threads, should be on
> 6.7.0 or later.** Before it, programs running at once in one process could be given each
> other's output, and a request to `nodus serve` that named no session could read, change or
> delete another session's memory (GHSA-v7q6-mggc-hf2m, medium, 0.3.0 to 6.6.1;
> [advisory](https://github.com/Masterplanner25/Nodus/security/advisories/GHSA-v7q6-mggc-hf2m)).
>
> **Anything that runs code you did not write should be on 6.3.0 or later.**
> Before it, guest code could call `tool_call("nodus_execute", ...)` and have
> the code it passed run with none of the runtime's confinement: no capability
> flags, `capability_policy`, `allowed_paths` or step budget, in `NodusRuntime`
> and `nodus serve` alike (GHSA-q4rf-c4xg-8hf5, critical, 0.5.0 to 6.2.0). And
> `extensions=` withheld its surfaces from top-level code only, not from imported
> module functions or host-registered tools (GHSA-23q4-82vg-4x2v, 5.10.0 to
> 6.2.0). Until you can upgrade, `capability_policy=DenyList("tool.invoke")`
> closes both ([release notes](https://github.com/Masterplanner25/Nodus/releases/tag/v6.3.0)).
>
> **On 6.4.0 or later** if a guest must not read your tool catalogue: through
> 6.3.0, `NodusRuntime(extensions=[])` refused a host-registered tool's
> invocation but still let the guest list and describe it (`tool_list`,
> `tool_lookup`, `tool_has`) and remove it for the run (`tool_unregister`), and
> every tool record carried the host's Python handler (#1164,
> [release notes](https://github.com/Masterplanner25/Nodus/releases/tag/v6.4.0)).
>
> **On 6.2.0 or later** for import confinement: before it, some forms of import path could load a module from outside the
> project root, in the CLI, `NodusRuntime(project_root=...)`, the LSP and the
> tooling loader (GHSA-6qxw-vwfr-mxqv;
> [release notes](https://github.com/Masterplanner25/Nodus/releases/tag/v6.2.0)).
>
> **Any `nodus serve` that accepts code you did not write should be on 6.1.0 or
> later.** From 5.10.0 to 6.0.2, a default server refused
> `import "std:subprocess"`, `std:http` and `std:env`, but ran the same
> capabilities called directly (`subprocess_run`, `http_get`, `env_get`). A
> confined `NodusRuntime` resuming a workflow had the same gap
> ([release notes](https://github.com/Masterplanner25/Nodus/releases/tag/v6.1.0)).
>
> **Two 5.x releases to skip.** **5.0.3** breaks `nodus-sdk` at construction
> (fixed in 5.0.4) and **5.7.0** makes `nodus check` reject correct code (fixed
> in 5.7.1).
>
> **Anything embedding a capability policy should be on 5.6.0 or later**: before
> it, a policy could be bypassed by writing the *async* form of a call.
>
> **Anything relying on `max_memory_mb` should be on 5.18.0 or later**: before
> it, a run that went past the ceiling and then ended within 256 instructions
> reported success with the oversized value (#999).

## Reporting a Vulnerability

If you discover a security vulnerability, **do not open a public GitHub issue**.

Instead:

1. Email the maintainer, **or**
2. Open a **private security report** via [GitHub's private vulnerability reporting](https://github.com/Masterplanner25/Nodus/security/advisories/new)

### What to Include

- Description of the vulnerability
- Steps to reproduce (minimal `.nd` script if applicable)
- Potential impact
- Suggested mitigation if known

## The default posture changed in v5.0.0

An **embedded** `NodusRuntime` denies subprocess, network and environment access
by default. Advice written against v4.x — including "a bare runtime can shell
out" — is now backwards. Grant explicitly:

```python
NodusRuntime(allow_subprocess=True, allow_network=True)
```

`allowed_paths` was already a jail on the current working directory and still is.

**`nodus run` and the rest of the CLI are deliberately unaffected**, and a test
pins both halves so the asymmetry is not tidied away by a later reader. What
deny-by-default protects is work you did not fully author; a developer running a
script they just wrote is not that.

**`nodus serve` is confined too, since v5.10.0** — code submitted to the server
cannot run subprocesses, open sockets or read the environment unless granted
with `--allow-subprocess` / `--allow-network` / `--allow-env`, narrowed by
`--allowed-commands` / `--allowed-hosts`.

**Since v5.13.0 the filesystem is confined as well.** Submitted code is jailed to
the server's working directory; `--allow-paths` widens or narrows it. Before that
it could read and write anywhere the server process could — and `--allow-paths`,
the documented mitigation, compared roots it had not normalised and so refused
every path including the ones it was given. If you run `nodus serve` on v5.12.0
or earlier, treat it as having no filesystem boundary.

**Since v5.15.0 a resume cannot exceed the bounds the host set.** A workflow
that parks at `workflow_wait` and resumes runs on a derived VM, and through
v5.14.0 that VM was given **no limits at all** — not the step budget, not the
wall-clock deadline, not the memory ceiling, and a *tighter* frame cap reverted
to the default. So a guest escaped every bound by parking and resuming, and the
caller's own deadline did not catch it: a deadline is only consulted every 100
instructions, and a program doing a handful of `resume_workflow` calls never
executes 100 more. Measured against v5.14.0 — 8 resumes and roughly 800 ms of
work inside a 300 ms budget, and about 270,000 instructions inside a budget of
5,000 (#873). Ceilings are inherited now, and the step budget is passed down as
the caller's *remainder* and charged back when the resume returns, so repeated
resumes accumulate rather than each receiving a fresh allowance.

**Also in v5.15.0: a module function's `agent_call` no longer reaches the
process-global agent registry.** A `NodusRuntime` given its own `agent_registry`
isolates agents per tenant (#185), and crossing into a module function undid it —
the same call answered from the tenant's registry at top level and from the
shared one inside a module. If you run more than one tenant in a process and
your tools call agents from module code, upgrade (#868).

**Since v5.14.0 the execution budget is bounded and settable.** Every program
submitted to the server runs under a wall-clock budget; `nodus serve
--time-limit SECS` sets the ceiling, and a request may pass `timeout_ms` to ask
for *less* — never more. Through v5.13.0 the budget was the CLI's 200 ms with no
way to raise it, and a step that exceeded it under the server did not time out:
it **hung the request forever**, so `while (true)` in a workflow step was a
one-line denial of service against any `nodus serve` instance (#862). A breach
now returns `ok: false` with `Execution timed out`. If you run `nodus serve` on
v5.13.0 or earlier, do not accept workflow submissions from callers you do not
trust to terminate.

## What Qualifies as a Security Issue

| Issue Type | Report As |
|---|---|
| Arbitrary code execution through the runtime | Security vulnerability |
| Sandbox escape (bypassing `allowed_paths`, step limits, etc.) | Security vulnerability |
| Unsafe filesystem access bypassing the allowlist | Security vulnerability |
| VM state corruption | Security vulnerability |
| Unsafe interpreter behavior (memory, stack) | Security vulnerability |
| General crashes and incorrect behavior | Normal GitHub issue |
| Feature requests | Normal GitHub issue |

## Responsible Disclosure Process

Once a vulnerability is reported:

1. It will be investigated by the maintainer
2. A fix will be developed
3. A patch release will be published
4. Contributors who report vulnerabilities responsibly will be credited in the release notes where appropriate

## Security Philosophy

Nodus prioritizes:

- **Predictable runtime behavior** — explicit execution semantics, no hidden side effects
- **Explicit sandboxing** — sandbox limits (steps, time, stdout, filesystem, input, call stack) are enforced by the runtime and configurable by the host
- **Minimal attack surface** — the language core is small; advanced capabilities live in runtime services that can be restricted or omitted

### Sandbox Controls

When embedding Nodus, configure appropriate limits for untrusted code:

```python
from nodus import NodusRuntime

rt = NodusRuntime(
    max_steps=50_000,              # instruction count cap
    timeout_ms=2000,               # wall-clock timeout
    max_stdout_chars=10_000,       # output cap
    allowed_paths=["/safe/dir"],   # filesystem allowlist
    allow_input=False,             # disallow input()
    max_frames=100,                # call stack depth cap
)
```

A sandbox error is raised as `err.kind = "sandbox"` inside scripts and as `RuntimeLimitExceeded` in the Python host.

One remaining gap is a **memory limit** — the amount of data a script can allocate in its VM state. All other sandbox dimensions (steps, time, stdout, filesystem, input, call stack) are enforced.

### Runtime Trust Model

- **Embedded mode** — the host controls all sandbox parameters; untrusted scripts should always run with limits configured
- **CLI mode** — `nodus run --step-limit N --time-limit N --allow-paths <paths>` for sandboxed execution from the command line
- **Server mode** — `nodus serve --auth-token <token>` requires an `Authorization` header on all HTTP requests; `--allow-paths` restricts filesystem access; `--time-limit SECS` bounds each submitted program (v5.14.0)

## Known Considerations

Because Nodus executes code, careful review of runtime and VM behavior is important when accepting scripts from untrusted sources. Always:

- Set `max_steps` and `timeout_ms` to prevent runaway scripts
- Set `allowed_paths` to prevent unauthorized filesystem access
- Set `allow_input=False` to prevent scripts from reading stdin
- Set `max_frames` to prevent stack overflow from pathological recursion
