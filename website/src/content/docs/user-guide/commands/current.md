---
title: current
description: Show the currently active version(s).
order: 6
category: user-guide
parent: Commands Reference
---

# current

Show the currently active version(s).

## Usage

```bash
# Show all active versions
> dtvem current

# Show active version for specific runtime
> dtvem current <runtime>
```

## Arguments

| Argument | Description |
|----------|-------------|
| `[runtime]` | Optional runtime name |

## Flags

| Flag | Description |
|------|-------------|
| `--yes, -y` | Automatically install missing versions |
| `--no-install, -n` | Skip install prompts entirely |

## Output

Shows a table with:
- Runtime name
- Configured version
- Installation status (`✓` installed, `✗` not installed)
- Source: the file that set the version, such as a project's `.dtvem/runtimes.json`, `.tool-versions` or `.nvmrc`, or the global `runtimes.json` (see [Version Files](/docs/user-guide/concepts#version-files))

Without a runtime argument, runtimes with no version configured are left out. A version file dtvem can't use, such as an `.nvmrc` that asks for `lts/*`, is reported as an error.

## Examples

```bash
# Show all current versions
> dtvem current
Runtime  Version  Status           Source
Python   3.12.0   ✓ installed      /home/user/myproject/.python-version
Node.js  20.10.0  ✓ installed      /home/user/myproject/.dtvem/runtimes.json
Ruby     3.2.0    ✗ not installed  /home/user/.dtvem/config/runtimes.json

Install missing version(s)? [Y/n]:

# Show current Python version
> dtvem current python
Runtime  Version  Status       Source
Python   3.12.0   ✓ installed  /home/user/myproject/.python-version

# Check without prompts (CI/CD)
> dtvem current --no-install
```

## Use Cases

### Verify Project Setup

After cloning a project, check if you have the required versions:

```bash
> cd myproject
> dtvem current
```

This works whichever version files the project uses. `dtvem install` with no arguments reads only `.dtvem/runtimes.json`, so `dtvem current` is the way to install what `.tool-versions`, `.nvmrc`, `.python-version` or `.ruby-version` asks for.

### CI/CD Pipelines

Check and install missing versions automatically:

```bash
> dtvem current --yes
```

<hr class="my-8 border-primary-400" />

## See Also

- [list](/docs/user-guide/commands/list) — List installed versions
- [which](/docs/user-guide/commands/which) — Show command paths
- [install](/docs/user-guide/commands/install) — Install versions
