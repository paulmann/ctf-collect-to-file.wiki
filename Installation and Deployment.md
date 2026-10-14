# Installation and Deployment

`ctf` is a single self-contained script per platform — there is nothing to compile and no package manager required. This page covers every supported installation path (Linux/macOS and Windows), the requirements matrix, verification, pinned-version deployment for fleets and air-gapped networks, and uninstallation.

## Contents

- [Requirements](#requirements)
- [Linux and macOS](#linux-and-macos)
- [The executable-bit gotcha](#the-executable-bit-gotcha)
- [Windows](#windows)
- [Verifying an installation](#verifying-an-installation)
- [Pinned-version deployment](#pinned-version-deployment)
- [Upgrading](#upgrading)
- [Uninstalling](#uninstalling)
- [Deployment patterns](#deployment-patterns)
- [See also](#see-also)

---

## Requirements

| Component | Requirement | Notes |
|:---|:---|:---|
| bash implementation (`ctf.sh`) | **bash 4.2+** | CentOS/RHEL 7 baseline. Deliberately avoids bash ≥ 4.3 features (`local -n`, `wait -n`, `mapfile -d`, `${v@Q}`); a static source-guard test enforces this. Non-bash shells are refused at startup. macOS ships bash 3.2 as `/bin/bash` — install a newer bash or invoke it explicitly (below). |
| Required tools | `awk`, `find`*, `sort`, `sed`, `head`, `tail`, `od`, `cat`, `wc`, `mktemp`, `stat` (or `wc` fallback), `date`, `dirname`, `basename` | *`find` is not required when every run uses `--git` or `--files-from`. Missing `awk` is a hard runtime error; missing `mktemp` blocks temp creation and safe self-update. GNU or BSD userland both work (`stat -c` → `stat -f` → `wc -c` fallback chain). |
| Optional tools | `file` (faster binary verdict), `git` (`--git`), `sha256sum`/`shasum` (`--dedup`, `--metadata`), `curl`/`wget`/`python3`/`perl` (`--update` transports) | All auto-detected; `ctf --print-config .` shows exactly what was found. |
| PowerShell port (`ctf.ps1`) | Windows PowerShell **5.1+**; installer wants **pwsh 7.6+** | Engine has no `#Requires` directives by decision, so 5.1 stays supported. |
| Platforms | Linux, macOS, Windows 10/11 | README badges; CI runs the suite on Ubuntu and macOS. |

## Linux and macOS

**From a clone, with make (recommended):**

```bash
git clone https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file

make install                        # user-level, into ~/.local/bin
sudo make install PREFIX=/usr/local # system-wide
make install PREFIX=/opt/ctf        # custom prefix
```

**Without make** (the installer is deliberately make-free — it must work where make is absent):

```bash
./install.sh --prefix "$HOME/.local"
bash install.sh --prefix "$HOME/.local"   # if the exec bit is missing (see below)
install.sh --dry-run                      # show actions, change nothing
```

What `install.sh` does (verified by reading `install.sh:60-97`):

1. Validates the source: `ctf.sh` must sit next to the installer and pass `bash -n` — a corrupt script is refused with `ctf.sh fails 'bash -n' — refusing to install`.
2. Extracts the version from the script's `CTF_SCRIPT_VERSION` constant.
3. Copies `ctf.sh` → `<bindir>/ctf.sh` with mode `0755` and symlinks `<bindir>/ctf` → `ctf.sh` (the short name).
4. Copies `ctf.ps1`, `ctf.bat`, `VERSION` alongside (mode `0644`) when present.
5. Prints a PATH hint if `<bindir>` is not already on `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Exit codes: `0` success, `2` argument error, `1` execution error.

**macOS with system bash 3.2:**

```bash
brew install bash            # or your preferred source of bash >= 4.2
/opt/homebrew/bin/bash /usr/local/bin/ctf --version
```

The shebang is `#!/usr/bin/env bash`, so the first bash on `PATH` wins — putting a modern bash earlier on `PATH` is enough for normal invocations. The guard messages (exit `1`):

```text
ctf: this script requires Bash; a non-bash shell was detected.
ctf: Bash 4.2 or newer is required (found 3.2.57(1)-release).
```

## The executable-bit gotcha

> [!WARNING]
> In v4.1.0 the files `ctf.sh` and `install.sh` are committed with mode `100644` — **no executable bit**. Running them directly from a fresh clone fails:
>
> ```text
> $ ./ctf.sh --version
> bash: ./ctf.sh: Permission denied
> ```
>
> This is a known open finding of the project's own external field report (`docs/field-report-2026-10-14/`), and the repository's own `tests/test_meta.sh` fails on it (our clean-clone run: 199 checks, 1 failure — exactly this one). Any of these works around it:
>
> ```bash
> bash ctf.sh --version        # run through bash
> bash install.sh --prefix ~/.local
> chmod +x ctf.sh install.sh   # local fix
> make install                 # make invokes the installer via bash and installs a 0755 copy
> ```
>
> An *installed* copy is fine: `install.sh` writes `<bindir>/ctf.sh` with mode `0755`.

## Windows

One command (details, layout rationale and the two measured launcher traps: [[Windows Guide]]):

```powershell
git clone https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file
pwsh -NoLogo -NoProfile -NonInteractive -File .\install-ctf.ps1
```

Installs into `%LOCALAPPDATA%\Programs\ctf` (override with `-InstallRoot`), puts only `bin\ctf.cmd` on the **user** PATH, and never edits the engine. No admin rights required for the default root.

## Verifying an installation

```bash
ctf --version
# ctf v4.1.0

ctf --print-config .
# script            ctf.sh v4.1.0
# path              /home/me/.local/bin/ctf.sh
# ...
# tools             awk=1 file=0 od=1 find=1 git=1 curl=1 wget=1 python3=1 perl=1
#                   sha256sum=1 stat_c=1 stat_f=0 stat_printf=1 grep_IZ=1
```

The `tools` lines are the capability report — they tell you which optional features are live on this machine (`file(1)` verdicts, `--git`, hashes, update transports, the `grep -IlZ` fast path). Then a smoke collection:

```bash
mkdir -p /tmp/ctf-smoke/src && printf 'print("hi")\n' > /tmp/ctf-smoke/src/a.py
ctf -e py --stats /tmp/ctf-smoke
# candidates=1
# collected=1
# ...
```

On Windows:

```powershell
pwsh -NoProfile -Command "ctf --version"   # ctf v4.1.0
cmd  /c "ctf --version"                     # ctf v4.1.0
```

## Pinned-version deployment

For fleets, CI images and air-gapped networks, install an exact version and verify it:

```bash
# by tag
git clone --branch v4.1.0 https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file && make install PREFIX=/opt/ctf

# or build a release tarball with checksum on one machine...
make dist
# dist/ctf-collect-to-file-4.1.0.tar.gz
# dist/ctf-collect-to-file-4.1.0.tar.gz.sha256

# ...and install from it on the target
sha256sum -c ctf-collect-to-file-4.1.0.tar.gz.sha256
tar -xzf ctf-collect-to-file-4.1.0.tar.gz
cd ctf-collect-to-file-4.1.0 && make install PREFIX=/opt/ctf
```

Vendoring a single file also works — `ctf.sh` has no sibling-file dependencies at runtime (`VERSION` next to the script is only consulted/refreshed by `--update`):

```bash
curl -fsSL -o /usr/local/bin/ctf \
  https://raw.githubusercontent.com/paulmann/ctf-collect-to-file/v4.1.0/ctf.sh
chmod 0755 /usr/local/bin/ctf
ctf --version
```

Point `CTF_UPDATE_BASE_URL` at an internal mirror to keep pinned installs updatable inside the perimeter ([[Self-Update Guide]]).

## Upgrading

| Method | Command | Notes |
|:---|:---|:---|
| Self-update | `ctf --check-update && ctf --update` | Validated download, timestamped `.bak` backup, inode-preserving write; channels `main`/`latest`/`<ref>` |
| Package-managed clone | `git pull && make install` | Pin with `git checkout v4.1.0` for controlled upgrades |
| Manual | re-download the file, `chmod 0755` | verify `sha256sum` against a trusted copy |

## Uninstalling

```bash
make uninstall                      # = install.sh --uninstall with the same PREFIX
./install.sh --prefix "$HOME/.local" --uninstall
```

Removes `<bindir>/ctf`, `ctf.sh`, `ctf.ps1`, `ctf.bat`, `VERSION`. On Windows:

```powershell
pwsh -File .\install-ctf.ps1 -Uninstall                       # default root
pwsh -File .\install-ctf.ps1 -InstallRoot C:\tools\ctf -Uninstall
```

removes the files and drops the `bin` directory from the user PATH.

## Deployment patterns

- **CI images**: bake the pinned tarball into the image; add `ctf --check-update` as a scheduled freshness gate (exit `3` = newer exists *or* unreachable — alert, don't necessarily fail).
- **Dev teams**: commit a `~/.ctfrc`-style config template to the repo; each developer sets `CTF_CONFIG` ([[Configuration Reference]]). Remember the measured precedence quirk: the config file overrides CLI flags for variables it sets.
- **Audit pipelines**: `ctf --git all --metadata --no-timestamp` produces byte-reproducible, hash-annotated snapshots that can be committed and diffed ([[Reproducibility and CI]]).
- **Air-gapped**: mirror `<base>/<channel>/{VERSION,ctf.sh,ctf.ps1,ctf.bat}` under `CTF_UPDATE_BASE_URL`; distribute checksums out of band — updates are content-validated but not signed ([[Security and Threat Model]]).

---

## See also

- [[Getting Started]] — first run in five minutes
- [[Windows Guide]] — installer layout, launcher traps, option parity
- [[Self-Update Guide]] — channels, validation gates, rollback
- [[Troubleshooting]] — installation and environment problems
- [[Configuration Reference]] — `CTF_CONFIG` and friends
