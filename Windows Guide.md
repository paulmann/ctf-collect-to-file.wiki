# Windows Guide

Windows runs `ctf` through the PowerShell port (`ctf.ps1`, 1 139 lines) with a thin `cmd` launcher (`ctf.bat`, 68 lines). The port produces **byte-identical documents** to the bash implementation (enforced by `tests/test_parity.sh`: 21 option combinations compared byte-for-byte, all 43 portable long options asserted to bind). This page covers installation, the two measured launcher traps that dictate the installed layout, the option-name differences you must know, and the port's honest limits.

> [!NOTE]
> Everything on this page comes from the repository's own measurements (README §10, CHANGELOG 4.1.0, taken on PowerShell 7.6) and from source reading at commit `c251daf`. The research sandbox for this wiki had no PowerShell, so the parity suite itself was not re-run here — it runs in the project's CI on every push.

## Contents

- [Installation](#installation)
- [Installed layout and why](#installed-layout-and-why)
- [Trap 1: PowerShell does not bind --long-options](#trap-1-powershell-does-not-bind---long-options)
- [Trap 2: cmd.exe delayed expansion eats exclamation marks](#trap-2-cmdexe-delayed-expansion-eats-exclamation-marks)
- [Using ctf from both shells](#using-ctf-from-both-shells)
- [Option-name parity table](#option-name-parity-table)
- [The --verbose no-op](#the---verbose-no-op)
- [Exit codes on Windows](#exit-codes-on-windows)
- [Default-exclude differences](#default-exclude-differences)
- [Line endings and linting](#line-endings-and-linting)
- [Manual installation](#manual-installation)
- [See also](#see-also)

---

## Installation

Requirements: **PowerShell 7.6+ (`pwsh`) for the installer**. The engine itself also runs on **Windows PowerShell 5.1** — `ctf.ps1` deliberately carries no `#Requires` directive and avoids PS7-only syntax (no ternary operator, no `??`, no `-AsHashtable`) so the port stays loadable on 5.1. No administrator rights are needed for the default per-user install.

```powershell
git clone https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file
pwsh -NoLogo -NoProfile -NonInteractive -File .\install-ctf.ps1
```

The installer copies the engine **byte for byte** (it never edits it), writes a launcher, and appends **one directory** to the **user** `PATH` — never the machine-wide `PATH`. PATH changes apply to new shells; restart open terminals. Default root: `%LOCALAPPDATA%\Programs\ctf`; machine-independent alternative: `-InstallRoot C:\tools\ctf`. Uninstall:

```powershell
pwsh -File .\install-ctf.ps1 -InstallRoot C:\tools\ctf -Uninstall
```

Verify from both shells:

```powershell
pwsh -NoProfile -Command "ctf --version"   # ctf v4.1.0
cmd  /c "ctf --version"                     # ctf v4.1.0
(Get-Command ctf).Source                    # ...\bin\ctf.cmd
```

## Installed layout and why

```text
<InstallRoot>\bin\ctf.cmd    launcher; ONLY this directory goes on PATH
<InstallRoot>\lib\ctf.ps1    the engine, byte-identical to the repository
<InstallRoot>\lib\ctf.bat    upstream launcher, kept for parity
<InstallRoot>\install-ctf.ps1
```

The engine is deliberately **not** on `PATH`. That looks like over-engineering until you see the two failure modes it prevents — both reproduced on PowerShell 7.6 before the launcher was written, both **silent** (no error, wrong result).

## Trap 1: PowerShell does not bind --long-options

PowerShell resolves a bare command name to a `.ps1` **in preference to** a `.cmd`, and it does not bind `--name`-style arguments to script parameters — the literal string becomes a positional argument. With `ctf.ps1` directly on `PATH`:

| Invocation | Expected | Actual (measured) |
|:---|:---|:---|
| `ctf --version` | prints the version | runs a **collection**: `"--version"` fills the positional `Extension`, producing `all---version-files.md` in the current directory |
| `ctf --ext php --output out.md .\src` | writes `out.md` | `A positional parameter cannot be found that accepts argument 'out.md'` |
| `ctf --toc` | adds a table of contents | writes `all---toc-files.md` |

The installer's `ctf.cmd` launcher avoids this by calling the engine as `pwsh -File …\ctf.ps1 %*` — under `-File`, PowerShell passes `--long-option` arguments through to the script's alias bindings (every long option is declared as a hyphenated `[Alias()]` on the corresponding parameter, `ctf.ps1:52-105`).

## Trap 2: cmd.exe delayed expansion eats exclamation marks

`cmd.exe` resolves a bare name to a `.bat`, and the upstream `ctf.bat` runs under `setlocal EnableExtensions EnableDelayedExpansion` (`ctf.bat:29`). Delayed expansion **deletes `!` characters from every argument**. Measured: a source path `B:\!1\for_ctf-collect-to-file` was truncated to `B:`, and the wrong directory was scanned — **with no error in the output at all**.

The launcher written by the installer therefore sets:

```bat
setlocal EnableExtensions DisableDelayedExpansion
```

and forwards arguments and exit code unchanged. Paths containing `!`, `&` or spaces survive intact — the `!` path is the regression this guards against. When you use the repository's `ctf.bat` directly (without the installer), keep this trap in mind for paths with `!`.

## Using ctf from both shells

```bat
rem cmd.exe — through the installed launcher or the repo launcher
ctf php C:\projects\src C:\out\bundle.md
ctf --check-update
ctf.bat --ext php,js --output bundle.md .\src
```

```powershell
# PowerShell — direct engine call
.\ctf.ps1 -Ext php,js -Source .\src -Output bundle.md
.\ctf.ps1 --ext php,js --output bundle.md .\src    # long forms bind via aliases
.\ctf.ps1 -Stats .\src
```

Positional form works like the bash version: `ctf.ps1 php .\src result.md`.

## Option-name parity table

PowerShell binds parameter names **case-insensitively**, so bash option pairs that differ only in case cannot both exist. This is a platform rule, not an oversight (README §10.3, verified by the project through the installed launcher):

| Feature | bash (`ctf.sh`) | Windows (`ctf.ps1`) |
|:---|:---|:---|
| version | `-V`, `--version` | `--version` only; **`-V` means `--verbose`** |
| exclude | `-E`, `--exclude` | `--exclude` only; **`-E` binds to `--ext`** |
| verbose | `-v`, `--verbose` | `-v`, `-Trace`, `--trace`; **`--verbose` is a silent no-op** (below) |
| config file | `-c`, `--config` | **not supported** |
| effective configuration | `--print-config` | **not supported** |
| `--files-from -` (stdin) | supported | exits `2` |
| `--git tracked` outside a repository | exits `2` with a git message | exits `2` |

Short forms that work on Windows: `-e` (`--ext`), `-o` (`--output`), `-F` (`--format`), `-d` (`--max-depth`), `-I` (`--include`), `-n` (`--dry-run`), `-q` (`--quiet`), `-v` (`--verbose`→trace), `-h` (`--help`), `-L` (`--follow`). Use long forms for everything else. `ctf.ps1 -Help` is the authoritative Windows option list.

## The --verbose no-op

Worth its own section because it fails **without a word**. The engine's debug flag is `$Trace` (alias `v`); `-Help` documents it as `-Trace` — "Debug output (equivalent of the bash `--verbose`)". The literal argument `--verbose` matches no script parameter, but PowerShell binds it to the **common** `-Verbose` parameter, so the call succeeds, prints nothing extra and exits `0`. Measured through the installed launcher on a tree containing a binary file — the single code path that emits a debug line:

| Argument | ctf debug lines emitted |
|:---|---:|
| `-v` | 1 |
| `-Trace` / `--trace` | 1 |
| `--verbose` | 0 |
| `-Verbose` | 0 |

The port also emits debug output from that **single call site** (the deterministic binary-skip), so `-v` is far quieter than bash `--verbose`, which logs every skip with its reason. For a per-file inventory on Windows use `--dry-run` (one TSV row per file) or read the skip-reasons table in the produced document.

## Exit codes on Windows

Same contract as bash — `0` success, `1` runtime, `2` usage, `3` update/network, `4` nothing collected with `--strict` — with two platform deltas:

- A PowerShell **parameter-binding** failure (wrong type, unknown parameter) exits `1`, not `2`; code `2` comes from the engine's own usage checks.
- `ctf.bat` adds exit `90` for launcher errors: `ctf.ps1` not found (next to the launcher, as `<launcher>.ps1`, or on `PATH`) or neither `pwsh.exe` nor `powershell.exe` available.

`--check-update` exits `3` when a newer version exists, so the CI-gate pattern works identically ([[Self-Update Guide]]).

## Default-exclude differences

The port ships a slightly different built-in exclude list (`ctf.ps1:126-150` vs `ctf.sh:78-95`; compared mechanically):

| Only in the PowerShell port | Only in the bash implementation |
|:---|:---|
| dirs: `bin\Debug`, `bin\Release` | dirs: `.bzr`, `.fossil-settings`, `jspm_packages`, `.eggs`, `.ipynb_checkpoints`, `.terragrunt-cache`, `.pnpm-store` |
| globs: `*.obj`, `*.pdb` | globs: `Gemfile.lock` |

Counts: bash 49 directories / 22 globs; port 44 directories / 23 globs. If your tree mixes ecosystems and you rely on default excludes for byte-parity between platforms, check `--list-default-excludes` on each (bash) or `-ListDefaultExcludes` (port) and pin explicit `--exclude-dir` flags in shared scripts.

## Line endings and linting

`.bat` and `.ps1` files are **CRLF** in the repository; `.sh`, `Makefile` and `.gitattributes` are **LF**. Both are enforced by `.gitattributes` and a CI job — normalising a Windows file to LF fails the build, because LF line endings break labels and `goto` in `cmd.exe`. Do not add `#Requires` directives to `ctf.ps1` without a matching decision (README §10.4): they would break Windows PowerShell 5.1 compatibility.

## Manual installation

If the installer cannot be used (README §10.1):

```powershell
$dest = "$([Environment]::GetFolderPath('LocalApplicationData'))\Programs\ctf"
New-Item -ItemType Directory -Path "$dest\bin","$dest\lib" -Force | Out-Null
Copy-Item ctf.ps1,ctf.bat,VERSION "$dest\lib" -Force
# create $dest\bin\ctf.cmd containing:
#   @echo off
#   setlocal EnableExtensions DisableDelayedExpansion
#   pwsh -NoLogo -NoProfile -NonInteractive -File "%~dp0..\lib\ctf.ps1" %*
#   endlocal & exit /b %ERRORLEVEL%
[Environment]::SetEnvironmentVariable('Path',
    ([Environment]::GetEnvironmentVariable('Path','User') + ";$dest\bin"), 'User')
```

The critical properties: only `bin` goes on `PATH`; delayed expansion stays **off**; the engine is invoked through `pwsh -File`.

---

## See also

- [[Installation and Deployment]] — Linux/macOS installs and requirements
- [[Options Reference]] — the full bash option surface
- [[Troubleshooting#windows-problems]] — symptom-first table of the traps above
- [[Architecture#the-powershell-port]] — how the port mirrors the bash pipeline
- [[Changelog and Versioning]] — what 4.1.0 added for Windows
