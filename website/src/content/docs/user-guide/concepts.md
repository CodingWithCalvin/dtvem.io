---
title: Core Concepts
description: Understand how dtvem works under the hood.
order: 1
category: user-guide
---

# Core Concepts

Understanding how dtvem works will help you use it more effectively. This page covers the key concepts: shims, version resolution, and the directory structure.

## Shim-Based Architecture

Unlike other version managers that require shell hooks (modifications to `.bashrc`, `.zshrc`, etc.), dtvem uses **shims** — lightweight wrapper executables that intercept commands and route them to the correct runtime version.

### How Shims Work

1. When you install dtvem, it adds `~/.dtvem/shims` to your PATH
2. When you install a runtime (e.g., Python), dtvem creates shim executables like `python`, `pip`, etc.
3. When you run `python`, your shell finds the shim in `~/.dtvem/shims/python`
4. The shim determines which version to use (local or global)
5. The shim executes the actual Python binary from the installed version

This approach has several advantages:

- **No shell configuration** — Works immediately after installation
- **Any shell** — Works in bash, zsh, fish, PowerShell, cmd.exe, and more
- **Instant switching** — No need to restart your shell when changing versions
- **Minimal overhead** — Shims add only 5-10ms per command

### Automatic Reshimming

When you install global packages (e.g., `npm install -g typescript`), new executables are added. dtvem detects this and prompts you to run `dtvem reshim` to create shims for the new commands.

## Version Resolution

dtvem determines which version to use based on a priority system:

### Priority Order

1. **Local version** — the nearest version file for the runtime, in the current directory or any parent directory (see [Version Files](#version-files))
2. **Global version** — `~/.dtvem/config/runtimes.json`
3. **System fallback** — If no dtvem version is configured, commands fall through to system-installed versions

A flag on the command line can set the version for a single command, ahead of all of these. See [Overriding the Version for One Command](#overriding-the-version-for-one-command).

### Local Versions

Local versions are configured per-project using a `.dtvem/runtimes.json` file:

```json
{
  "python": "3.12.0",
  "node": "20.10.0"
}
```

When you `cd` into a directory (or any subdirectory) containing this file, dtvem automatically uses these versions. This is perfect for:

- Ensuring all team members use the same versions
- Different projects using different versions
- Reproducible builds in CI/CD

Set a local version with:

```bash
> dtvem local python 3.12.0
```

`dtvem local` writes `.dtvem/runtimes.json`, but you don't have to use it: dtvem also reads the version files other tools use, so a project already pinned with `.nvmrc`, `.python-version`, `.tool-versions` and the like works as it is.

### Version Files

In each directory, dtvem checks these files in order and uses the first one that sets a version for the runtime:

| Order | File | Runtime | Also used by |
|-------|------|---------|--------------|
| 1 | `.dtvem/runtimes.json` | All | — |
| 2 | `.tool-versions` | All | asdf, mise |
| 3 | `.node-version`, then `.nvmrc` | Node.js | fnm, nodenv, nvm |
| 3 | `.python-version` | Python | pyenv, uv |
| 3 | `.ruby-version` | Ruby | rbenv, chruby, rvm |
| 4 | `.venv/pyvenv.cfg` | Python | venv, uv |

A `.dtvem/runtimes.json` or `.tool-versions` that doesn't list the runtime is skipped. A `.tool-versions` that pins only `golang`, for example, doesn't hide the `.nvmrc` beside it or a pin in a parent directory.

#### What a Version File Can Contain

- **A version number**, exact (`22.12.0`) or partial (`22`, `22.12`). A partial version uses the newest installed version that matches, so `22` picks your newest installed 22.x. Partial versions work in these files only; `.dtvem/runtimes.json` takes exact versions.
- **The runtime's usual prefix**: `v22.12.0` for Node.js, `python-3.12.4` for Python, `ruby-3.3.6` for Ruby.
- **Ruby pre-releases**, as exact versions such as `4.0.0-preview2` or `3.4.0-rc1`. A release ranks above its own pre-releases, so `4.0` picks 4.0.0 over 4.0.0-preview2.
- **Comments and blank lines**, which are skipped. dtvem uses the first word of the first remaining line, as pyenv and rbenv do.

In `.tool-versions`, each line is `<tool> <version>...`. dtvem reads the line for `nodejs` (or `node`), `python` or `ruby`, uses its first version, and ignores the lines for other tools:

```
# .tool-versions
golang 1.23.0
nodejs 22.12.0
python 3.12.4 3.11.9
```

Here Node.js resolves to 22.12.0 and Python to 3.12.4.

Values that aren't version numbers are not supported. These include `.nvmrc` aliases like `lts/*` or `lts/iron`, pyenv's `system` or a virtualenv name in `.python-version`, `system`, `ref:` or `path:` in `.tool-versions`, and an empty file. dtvem reports them instead of quietly using another version, so a project's pin is never silently ignored:

```
✗ /home/user/projects/myapp/.nvmrc asks for "lts/*": dtvem supports only version numbers (x, x.y or x.y.z)
```

#### Python Virtual Environments

When nothing else in a directory pins Python, dtvem reads the project's `.venv/pyvenv.cfg` and uses the Python version the virtual environment was built from:

- **Exact version first.** If that version isn't installed, dtvem uses the newest installed version with the same major.minor, since a virtual environment's compiled packages depend on the minor version. If there's none, it reports the major.minor (for example, Python 3.12) as not installed.
- **dtvem's own install runs**, not the virtual environment's interpreter. To use the packages installed in the environment, activate it or use `uv run`.
- **Some `.venv` directories are ignored**: one without a `pyvenv.cfg`, and one in your home directory, which is a user-wide environment rather than a project's.

#### Seeing Which File Set a Version

`dtvem current` shows each runtime's version and the file that set it:

```
> dtvem current node
Runtime  Version  Status       Source
Node.js  22.12.0  ✓ installed  /home/user/projects/myapp/.nvmrc
```

If a version isn't installed, `dtvem current` offers to install it, and `dtvem current --yes` installs it without asking. `dtvem install` with no arguments reads only `.dtvem/runtimes.json`, so use `dtvem current` to install what the other version files ask for.

### Global Versions

Global versions are your default fallback when no local version is configured:

```bash
> dtvem global python 3.12.0
```

Global configuration is stored in `~/.dtvem/config/runtimes.json`.

### Directory Walking

When resolving a local version, dtvem starts in your current working directory and walks up toward the filesystem root. The nearest directory with a [version file](#version-files) that sets a version for the runtime wins:

```
/home/user/projects/myapp/src/components/   (nothing here)
/home/user/projects/myapp/src/              (nothing here)
/home/user/projects/myapp/                  .nvmrc  ← Found!
/home/user/projects/                        .dtvem/runtimes.json  (not reached)
```

The walk includes your home directory. A version file there, such as an asdf user's `~/.tool-versions` or a `~/.nvmrc`, applies to every directory under your home that doesn't pin its own version, ahead of the global version.

### Overriding the Version for One Command

Sometimes you need to run one command with a different version than the one your project pins, without editing the project's version file. Add one of these flags to any command dtvem shims (`node`, `npm`, `npx`, `python`, `pip`, `ruby`, `gem`, global package commands like `tsc`, and so on):

| Flag | Runs the command with |
|------|-----------------------|
| `--dtvem-version-override` | The runtime's global version |
| `--dtvem-version=<version>` or `--dtvem-version <version>` | The version you name |

```bash
# Use your global Node.js version instead of the project's
> npm run start --dtvem-version-override

# Use a specific installed version
> node app.js --dtvem-version=20.11.0

# A partial version picks the newest installed match (here, the newest 20.x)
> npm test --dtvem-version=20
```

How the flags work:

- **They can go anywhere** in the command's arguments. The shim takes them out before running the command, so the command itself never sees them.
- **Commands it starts use the same version.** The shim puts that version's executables first on the command's PATH, so anything the command runs, such as the `node` behind `npm run start`, uses the version you chose instead of going back through the shims and picking up the project's version again.
- **Typos are caught.** Any other argument starting with `--dtvem-` is an error, so a mistyped flag is never passed on to the command. Using both flags at once is an error too.
- **The version must be installed.** A version that isn't installed is reported the same way as a pinned one (see below). `--dtvem-version-override` needs a global version; set one with `dtvem global <runtime> <version>`.

There is no environment variable for this: an override applies only to the command you add the flag to.

### When a Pinned Version Isn't Installed

If a project pins a version you haven't installed, the shim tells you which file asked for it, how to install it, and how to run the command with a version you already have. For example, in a project whose `.nvmrc` asks for Node.js 22.12.0, with only 20.11.0 installed and set as your global version:

```
> npm run start
✗ Node.js 22.12.0 is not installed
→ Set by: /home/user/projects/myapp/.nvmrc
→ To install it, run: dtvem install node 22.12.0
→ Or change /home/user/projects/myapp/.nvmrc to an installed version, such as 20.11.0
→ Or run it with your global version, Node.js 20.11.0: npm run start --dtvem-version-override
dtvem shim error: version not installed
```

The suggestions depend on where the version came from:

- **A project file** — change the file to an installed version (for a Python `.venv`, recreate it with an installed Python), or rerun the command with one of the flags above. dtvem suggests your global version when it is installed, and otherwise the newest installed version.
- **Your global version** — switch the global version with `dtvem global`.
- **A `--dtvem-version` flag** — pass an installed version instead.

You get the same advice when the active version is installed but doesn't have the command you ran, such as `tsc` installed as a global package in another Node.js version only.

## Directory Structure

dtvem organizes its files in a consistent structure across platforms.

### Installation Directory

| Platform | Default Location |
|----------|-----------------|
| Linux | `~/.local/share/dtvem` (XDG-compliant) |
| macOS | `~/.dtvem` |
| Windows | `%USERPROFILE%\.dtvem` |

You can override this with the `DTVEM_ROOT` environment variable.

### Directory Layout

```
~/.dtvem/
├── shims/              # Shim executables (added to PATH)
│   ├── python
│   ├── pip
│   ├── node
│   ├── npm
│   └── ...
├── versions/           # Installed runtime versions
│   ├── python/
│   │   ├── 3.11.0/
│   │   └── 3.12.0/
│   ├── node/
│   │   ├── 18.19.0/
│   │   └── 20.10.0/
│   └── ruby/
│       └── 3.2.0/
├── config/
│   └── runtimes.json   # Global version configuration
└── cache/
    ├── shim-map.json   # Shim-to-runtime mapping
    └── manifests/      # Cached version manifests
```

### Project Configuration

In your project directory:

```
myproject/
├── .dtvem/
│   └── runtimes.json   # Local version configuration
├── src/
└── ...
```

<hr class="my-8 border-primary-400" />

## Next Steps

- [Commands Reference](/docs/user-guide/commands/overview) — Full documentation of all commands
- [Configuration](/docs/user-guide/configuration) — Environment variables and config files
- [Supported Runtimes](/docs/user-guide/runtimes/overview) — Details on Python, Node.js, and Ruby support
