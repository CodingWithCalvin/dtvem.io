---
title: Python
description: Python runtime support in dtvem.
order: 1
category: user-guide
parent: Supported Runtimes
---

# Python

dtvem provides first-class support for Python with fast, prebuilt binaries.

## Quick Start

```bash
# Install Python
> dtvem install python 3.12.0

# Set global version
> dtvem global python 3.12.0

# Set local version
> dtvem local python 3.12.0
```

## Details

| Property | Value |
|----------|-------|
| **Provider** | `python` |
| **Shims** | `python`, `python3`, `pip`, `pip3` |
| **Version format** | `3.12.0`, `3.11.7`, `3.10.13` |
| **Version files** | `.dtvem/runtimes.json`, `.tool-versions`, `.python-version`, `.venv/pyvenv.cfg` |

## Features

- **Fast installation** — Prebuilt binaries install in ~30 seconds
- **pip included** — Ready to use immediately
- **Cross-platform** — Works on Windows, macOS, and Linux
- **No compilation** — No build tools required

## Version Files

Besides `.dtvem/runtimes.json`, dtvem reads the files pyenv, uv, asdf and mise use, so a Python project set up for one of them works as it is:

- **`.tool-versions`** — the `python` line
- **`.python-version`** — an exact (`3.12.4`) or partial (`3.12`, which picks your newest installed 3.12.x) version, with or without a `python-` prefix. pyenv's `system` and virtualenv names are not supported, and dtvem reports them as errors.
- **`.venv/pyvenv.cfg`** — when nothing else in the directory pins Python, dtvem uses the version the project's virtual environment was built from: that exact version if it's installed, otherwise your newest installed version with the same major.minor.

dtvem runs its own install of that Python, not the virtual environment's interpreter, so activate the environment or use `uv run` to use its packages. See [Version Files](/docs/user-guide/concepts#version-files) for the full rules.

## Global Packages

When you install packages with pip, new executables may be added. Run `reshim` to create shims for them:

```bash
> pip install black flake8 mypy
> dtvem reshim
> black --version
```

<hr class="my-8 border-primary-400" />

## See Also

- [install](/docs/user-guide/commands/install) — Install Python versions
- [reshim](/docs/user-guide/commands/reshim) — Create shims for new packages
