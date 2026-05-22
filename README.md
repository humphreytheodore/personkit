# personkit

`personkit` is the command-line tool for the **dotPerson** memory layer — a sovereign, portable, user-owned memory and identity layer that travels with you across AI surfaces.

This repository hosts the **pre-built binaries and one-line installers** for `personkit`. The source lives in a private monorepo and is released under the Business Source License 1.1 (converts to Apache-2.0 on 2030-05-19).

## Install

**macOS / Linux**

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/humphreytheodore/personkit/releases/latest/download/personkit-installer.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://github.com/humphreytheodore/personkit/releases/latest/download/personkit-installer.ps1 | iex
```

The installer drops `personkit` into `~/.dotperson/bin`. Run `personkit --help` to get started.

## Supported platforms

| OS | Architectures |
|----|---------------|
| macOS | Apple Silicon (`aarch64`) · Intel (`x86_64`) |
| Linux | `x86_64` · `aarch64` |
| Windows | `x86_64` |

## Verifying downloads

Every archive ships with a matching `*.sha256`. For example:

```sh
shasum -a 256 -c personkit-x86_64-apple-darwin.tar.xz.sha256
```

---

© dotPerson PBC. Binaries distributed under BSL 1.1.
