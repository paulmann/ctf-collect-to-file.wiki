# Self-Update Guide

`ctf` can check for and install its own newer versions with `--check-update` and `--update`. The flow is built around one principle (decision DR-14): **validate everything before touching the installed script** — a failed download, an HTML error page or a broken script never overwrites a working tool. This page documents the complete mechanism, every refusal message, rollback, mirrors for air-gapped environments, and the honest limits (no signature verification). All behaviour was re-verified by probe against a local HTTP server at commit `c251daf`.

## Contents

- [Quick reference](#quick-reference)
- [Update channels](#update-channels)
- [What --check-update reports](#what---check-update-reports)
- [The --update sequence](#the---update-sequence)
- [Validation gates and refusal messages](#validation-gates-and-refusal-messages)
- [Transport chain](#transport-chain)
- [Rollback](#rollback)
- [Mirrors and air-gapped environments](#mirrors-and-air-gapped-environments)
- [CI gate pattern](#ci-gate-pattern)
- [Security properties and limits](#security-properties-and-limits)
- [See also](#see-also)

---

## Quick reference

```bash
ctf --check-update                       # report; exit 0 up-to-date, 3 newer-or-unreachable
ctf --update                             # install the newer version over this script
ctf --update --update-channel latest     # newest GitHub release tag instead of main
ctf --update --update-channel v4.1.0     # any branch or tag
ctf --update --update-force              # reinstall even when identical
ctf --update --update-timeout 30         # per-request timeout, seconds (default 15)
CTF_UPDATE_BASE_URL=https://mirror.internal/ctf ctf --update   # private mirror
```

> [!IMPORTANT]
> `--update-force` and `--update-channel` are **modifiers, not commands**. Alone they do nothing update-related — the run proceeds as a normal collection (verified: `ctf --update-force --stats .` printed statistics, exit `0`). Always combine them with `--update` (or `--check-update` for the channel).

## Update channels

| Channel | Resolves to | URL used |
|:---|:---|:---|
| `main` (default) | head of the `main` branch | `https://raw.githubusercontent.com/paulmann/ctf-collect-to-file/main/…` |
| `latest` | the newest **release tag**, resolved via `https://api.github.com/repos/paulmann/ctf-collect-to-file/releases/latest` (`tag_name` field); falls back to `main` if the API answer has no tag | `…/ctf-collect-to-file/<tag>/…` |
| any ref | used verbatim as branch/tag name | `…/ctf-collect-to-file/<ref>/…` |

Channel names must match `^[A-Za-z0-9._/-]+$` (validation, exit `2` otherwise). The default channel can be set with `CTF_UPDATE_CHANNEL`; the whole download root with `CTF_UPDATE_BASE_URL`.

> [!NOTE]
> The default channel is `main` — the **branch head**, not the latest release. Between releases, `main` can be ahead of the newest tag. Pin `--update-channel latest` (or an exact tag) if you want release-only updates.

## What --check-update reports

Always exactly one machine-readable line on stdout, then an exit code:

```text
local=4.1.0 remote=4.2.0 channel=main status=newer          # exit 3
local=4.1.0 remote=4.1.0 channel=main status=up-to-date      # exit 0
local=4.1.0 remote=unknown channel=main status=unreachable   # exit 3
```

Exit `3` covers **both** "a newer version exists" and "the lookup failed" — decision DR-15 accepts the ambiguity deliberately: for a CI gate, both mean "installed version not confirmed current". Read the `status=` field to tell them apart. The remote `VERSION` file must match `^v?[0-9]+(\.[0-9]+)*$`; anything else (an HTML error page, a proxy interstitial) counts as unreachable. Version comparison is dotted-numeric per component (`version_gt`, no `sort -V` dependency), so `4.10.0 > 4.9.0`.

## The --update sequence

Verified end-to-end by probe (local HTTP server; results in the table below). Source: `do_update` (`ctf.sh:999-1075`).

```mermaid
flowchart TD
    A["Resolve channel → base URL"] --> B["GET base/VERSION"]
    B -- fail --> X1["exit 3: Cannot read .../VERSION"]
    B -- ok --> C{"remote > local? (or --update-force)"}
    C -- no --> Z["exit 0: Already up to date"]
    C -- yes --> D["mktemp; GET base/ctf.sh → temp"]
    D -- fail --> X2["exit 3: Download ... failed"]
    D -- ok --> E{"Gate 1: size ≥ 4096 B"}
    E -- fail --> X3["exit 3: refusing (probably an error page)"]
    E -- pass --> F{"Gate 2: first line starts with #!"}
    F -- fail --> X4["exit 3: does not start with a shebang"]
    F -- pass --> G{"Gate 3: bash -n parses clean"}
    G -- fail --> X5["exit 3: fails 'bash -n'"]
    G -- pass --> H{"Gate 4: embedded CTF_SCRIPT_VERSION == remote VERSION?"}
    H -- mismatch --> H2["WARN, trust the script's embedded version"]
    H -- match --> I
    H2 --> I["Backup: cp -p ctf.sh ctf.sh.bak-<UTC yyyyymmddHHMMSS>"]
    I --> J{"target writable?"}
    J -- no --> X6["exit 3: keeps download at temp path, prints manual cp hint"]
    J -- yes --> K["cat temp > target (THROUGH the existing inode)"]
    K -- fail --> L["mv -f fallback"]
    L -- fail --> X7["restore backup, exit 3"]
    K -- ok --> M["chmod saved mode; rm temp"]
    L -- ok --> M
    M --> N["Refresh siblings if present:<br/>VERSION, ctf.ps1, ctf.bat<br/>(each via .new + mv)"]
    N --> O["exit 0: Installed ctf vX.Y.Z → path"]
```

Key properties (each covered by `tests/test_update.sh` and re-verified by probe):

- **The write goes through the existing inode** (`cat > target`), so ownership, permission bits and hard links survive the update; `mv` is only a fallback.
- **The backup is created before the write** (`cp -p`, timestamped `ctf.sh.bak-YYYYMMDDhhmmss` UTC). If the backup cannot be created, the update proceeds with a warning — `Could not create a backup copy.`
- **Siblings refresh conditionally**: `VERSION`, `ctf.ps1`, `ctf.bat` are re-downloaded only if they already exist next to the script, and each is written via a `.new` temp + `mv`.
- If the installed script is a **symlink**, the resolved target is updated (`readlink -f`).

## Validation gates and refusal messages

Probe results against a local server (installed copy byte-compared after every refusal):

| Scenario | Exit | Message (verbatim prefix) | Installed copy |
|:---|:---|:---|:---|
| 6-byte download | `3` | `Downloaded only 6 bytes — refusing (probably an error page).` | untouched |
| 5 KB of `x`, no shebang | `3` | `Downloaded file does not start with a shebang — refusing.` | untouched |
| Shebang + syntax error | `3` | `Downloaded file fails 'bash -n' — refusing to install.` | untouched |
| HTML 404 page (~6 KB) | `3` | shebang refusal (same as above) | untouched |
| Valid script, newer version | `0` | `Installed ctf v9.9.9 → <path>` (+ `Backup: <path>.bak-…`) | replaced; `.bak` present; siblings refreshed |
| Same version, `--update` | `0` | `Already up to date (4.1.0).` | untouched |
| Same version, `--update --update-force` | `0` | reinstall + `Installed ctf v…` | replaced |
| Remote VERSION ≠ embedded version | `0` | `[WARN] Remote VERSION says X, the script embeds Y. Trusting the script.` | replaced, version = embedded |
| Target not writable | `3` | `'<path>' is not writable. The download is kept at '<tmp>'. Install manually: cp '<tmp>' '<path>'` | untouched |

Gate 4 deserves a note: when the mirror's `VERSION` and the script's embedded `CTF_SCRIPT_VERSION` disagree, the **script wins** and a warning says so — a mirror serving stale metadata cannot make `ctf` misreport its version after install.

## Transport chain

`http_detect` picks the first available (`ctf.sh:865-871`); `-v` logs the choice (`[DEBUG] http transport: python3`):

| Order | Tool | Invocation | TLS | Timeout flag |
|:---|:---|:---|:---|:---|
| 1 | `curl` | `curl -fsSL --max-time N -- URL` | yes | `--max-time` |
| 2 | `wget` | `wget -q -T N -t 1 -O - -- URL` | yes | `-T` |
| 3 | `python3` | stdlib `urllib.request` heredoc, UA `ctf-selfupdate`, exit 22 on any error | yes | `timeout=` |
| 4 | `perl` | `HTTP::Tiny` (if installed), UA `ctf-selfupdate` | yes | `timeout =>` |
| 5 | bash `/dev/tcp` | hand-rolled HTTP/1.0 GET, ≤ 5 redirects | **no** | none (bash defaults) |

The last resort refuses HTTPS explicitly instead of failing mysteriously:

```text
ctf: HTTPS requires curl, wget, python3 or perl (bash /dev/tcp has no TLS).
```

In the probe sandbox (no curl/wget) the chain correctly resolved to `python3`.

## Rollback

Every successful update leaves a timestamped backup next to the script:

```bash
ls ~/.local/bin/ctf.sh.bak-*          # e.g. ctf.sh.bak-20261014120000
cp -p ~/.local/bin/ctf.sh.bak-20261014120000 ~/.local/bin/ctf.sh   # roll back
ctf --version
```

Automatic rollback happens only for a failed write (restore from the fresh backup, exit `3`). A *successful* install of a script you later dislike is a manual `cp` — the backups are never garbage-collected, so `make clean` in a source tree deletes `*.bak-*` files.

## Mirrors and air-gapped environments

`CTF_UPDATE_BASE_URL` replaces the download root for the whole flow — `VERSION`, `ctf.sh` and the sibling files are all fetched as `<base>/<channel>/<file>`:

```bash
# internal mirror layout expected by ctf:
#   https://mirror.internal/ctf/main/VERSION
#   https://mirror.internal/ctf/main/ctf.sh
#   https://mirror.internal/ctf/main/ctf.ps1   (optional)
#   https://mirror.internal/ctf/main/ctf.bat   (optional)
export CTF_UPDATE_BASE_URL=https://mirror.internal/ctf
ctf --check-update     # prints the resolved base in the [INFO] line
ctf --update
```

This is exactly how the test suite exercises the updater without internet access. For fully air-gapped fleets, serve a pinned copy plus its `sha256sum` and consider skipping `--update` entirely in favour of config-management deployment — see the security limits below.

## CI gate pattern

```bash
# fail the pipeline when the pinned tool is stale or unverifiable
if ctf --check-update; then
  echo "ctf is current"
else
  ctf --check-update 2>/dev/null | grep -q 'status=newer' \
    && echo "UPDATE AVAILABLE" || echo "REMOTE UNREACHABLE"
  exit 1
fi
```

One request (`VERSION` on the chosen channel), one line of output, exit `0`/`3`. With `--update-channel latest` the gate tracks releases; with `main` it tracks the branch.

## Security properties and limits

What the mechanism **guarantees** (verified):

- A syntactically broken, truncated or non-script download can never replace the installed tool.
- The previous version is always one `cp` away after a successful update.
- Ownership/mode/hard links survive (inode write).
- With curl/wget/python3/perl, transport is HTTPS to GitHub (or your mirror).

What it does **not** guarantee — stated plainly by the author (`docs/ANALYSIS.md`, residual limitation 7):

> [!WARNING]
> **There is no cryptographic signature or checksum verification of the download.** The gates prove "this is a parseable bash script of plausible size whose embedded version matches", not "this came from the author". Threats not covered: a compromised mirror, a MITM on the bash `/dev/tcp` transport (plain HTTP), or a compromised upstream repository. Mitigations: use a TLS transport, pin `CTF_UPDATE_BASE_URL` to infrastructure you control, distribute and verify `sha256sum` out of band (`make dist` emits `.tar.gz.sha256`), or don't use `--update` at all and install from pinned tags. Full analysis: [[Security and Threat Model]].

---

## See also

- [[Security and Threat Model]] — the update flow inside the whole threat model
- [[Installation and Deployment]] — pinned-tag installs without `--update`
- [[Reproducibility and CI]] — the CI gate in a full pipeline
- [[Troubleshooting#self-update-problems]] — every refusal message with fixes
- [[Configuration Reference]] — `CTF_UPDATE_*` variables
