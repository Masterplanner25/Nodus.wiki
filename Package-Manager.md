# Package Manager

Nodus includes a local-first package manager for managing external dependencies. Projects declare dependencies in `nodus.toml`, lock them in `nodus.lock`, and install them to `.nodus/modules/`.

## Project Files

| File / Directory | Purpose |
|---|---|
| `nodus.toml` | Project manifest: name, version, dependencies |
| `nodus.lock` | Pinned resolved versions and hashes |
| `.nodus/modules/` | Installed package files |
| `src/main.nd` | Default entry point created by `nodus init` |

## Initializing a Project

```bash
nodus init
```

Creates `nodus.toml`, `src/main.nd`, and `.nodus/modules/`.

## Manifest Format

```toml
[package]
name = "myapp"
version = "1.0.0"
registry_url = "https://registry.example.com"   # optional

[dependencies]
utils      = "^1.0.0"
json_tools = "~2.1.0"
exact_pkg  = "1.0.0"
locallib   = { path = "../locallib" }
```

### Semver Constraint Syntax

| Constraint | Meaning |
|---|---|
| `"^1.0.0"` | Compatible: `>=1.0.0, <2.0.0` |
| `"~1.0.0"` | Patch-level: `>=1.0.0, <1.1.0` |
| `"1.0.0"` | Exact version only |
| `">=1.0.0"` | Minimum version, no upper bound |

## Commands

```bash
nodus init                                    # initialize project
nodus install                                 # install all deps from nodus.toml
nodus install --registry <url>               # use specific registry URL
nodus add <pkg> "^1.0.0"                     # add registry dep, install, update lock
nodus add <pkg> --path ../locallib           # add local path dep
nodus remove <pkg>                           # remove dep from manifest and install
nodus update                                 # refresh deps and lockfile
nodus package-list                           # list declared + resolved deps
```

## Installing Dependencies

```bash
nodus install
```

Resolution order for registry URL:
1. `--registry <url>` CLI flag
2. `NODUS_REGISTRY_URL` environment variable
3. `registry_url` in `[package]` section of `nodus.toml`
4. Falls back to local `.nodus/registry.toml`

## Using Installed Packages

Installed packages are imported with the `package:module` syntax:

```nd
import "utils:strings"
import { parse } from "json_tools:parser"
```

This resolves to `.nodus/modules/utils/strings.nd`.

## Lockfile Format

`nodus.lock` records deterministic, sorted resolved dependencies:

```toml
[[package]]
name = "utils"
version = "1.2.0"
source = "registry"
url = "https://registry.example.com/dist/utils-1.2.0.tar.gz"
hash = "sha256:abcdef..."
path = ".nodus/modules/utils"

[[package]]
name = "locallib"
version = "0.1.0"
source = "path"
path = "../locallib"
hash = "sha256:def456..."
```

Entries are sorted by package name for stable output.

## Registry Authentication

Package registries may require authentication.

### Token Resolution Order

1. `--registry-token <token>` CLI flag (highest priority)
2. `NODUS_REGISTRY_TOKEN` environment variable
3. `~/.nodus/config.toml` user config file
4. Unauthenticated (no token)

### Login / Logout

```bash
nodus login                                          # interactive token entry
nodus login --registry https://reg.example.com      # per-registry token
nodus logout
nodus logout --registry https://reg.example.com
```

This stores tokens in `~/.nodus/config.toml`. **Do not commit this file.**

### Config File Format

```toml
# ~/.nodus/config.toml
[registry]
token = "global-default-token"

[registry."https://specific-registry.com"]
token = "registry-specific-token"
```

## Publishing Packages

1. Ensure `nodus.toml` has `[package]` with `name` and `version`
2. `nodus login --registry https://your-registry.example.com`
3. `nodus publish`

```bash
nodus publish
nodus publish --registry <url>
nodus publish --registry-token <token>
```

Published versions are **immutable** — the registry returns 409 Conflict if you attempt to republish. Increment the version number for each publish.

### Archive Exclusions

`nodus publish` creates a `.tar.gz` and excludes:

| Excluded | Reason |
|---|---|
| `.nodus/` | Build artifacts and local cache |
| `__pycache__/`, `*.pyc` | Python cache files |
| `.git/` | Version control history |
| `nodus.lock` | Recipients resolve their own lockfile |
| `.gitignore`, `.github/` | VCS metadata |

### Registry Protocol

**Fetch:** `GET {registry_url}/packages/{name}` returns:
```json
{
  "name": "utils",
  "versions": [
    {"version": "1.0.0", "url": "https://.../utils-1.0.0.tar.gz", "sha256": "abc..."}
  ]
}
```

**Publish:** `POST {registry_url}/packages/{name}/{version}` with `Authorization: Bearer <token>`, `Content-Type: application/octet-stream`, `X-SHA256: <hex>`, body: raw `.tar.gz` bytes.

**Publish responses:**
- `201 Created` — success
- `401 Unauthorized` — missing/invalid token
- `409 Conflict` — version already exists

## NODUS_SERVER_TOKEN vs NODUS_REGISTRY_TOKEN

These are separate tokens for separate concerns:

- `NODUS_REGISTRY_TOKEN` — authenticates `nodus install` / `nodus publish` requests to a **package registry**
- `NODUS_SERVER_TOKEN` — authenticates HTTP requests to a running **Nodus server** (`nodus serve`)

## Security Note

SHA-256 of every downloaded archive is verified before extraction. A checksum mismatch aborts the install and raises `RegistryError`.

## Related

- [[Modules and Imports]] — import syntax and resolution rules
- [[Getting Started]] — quickstart with package dependencies
