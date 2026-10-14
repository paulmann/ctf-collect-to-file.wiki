# Security and Threat Model

`ctf` reads untrusted directory trees, writes one user-chosen file, and can replace its own code over the network. This page documents the threat model, every defence that was **verified by execution or traced to a source line**, the residual risks the author documents, and the defects still open in v4.1.0. It is written for users who run `ctf` on machines and trees they do not fully control, and for reviewers assessing it for pipeline use.

## Contents

- [Threat model at a glance](#threat-model-at-a-glance)
- [Trust boundaries](#trust-boundaries)
- [Verified defences](#verified-defences)
  - [No code execution from data](#no-code-execution-from-data)
  - [Config file is data, not code](#config-file-is-data-not-code)
  - [Markdown injection resistance](#markdown-injection-resistance)
  - [Output-path safety](#output-path-safety)
  - [JSON safety](#json-safety)
- [Self-update integrity](#self-update-integrity)
- [Residual risks](#residual-risks)
- [Open defects in v4.1.0](#open-defects-in-v410)
- [OWASP mapping](#owasp-mapping)
- [Hardening checklist](#hardening-checklist)
- [See also](#see-also)

---

## Threat model at a glance

```mermaid
flowchart LR
    subgraph UNTRUSTED["Untrusted inputs"]
        T1["Directory tree content<br/>(arbitrary bytes, any encodings)"]
        T2["File and directory names<br/>(spaces, quotes, backticks, $, ;, TAB, LF)"]
        T3["Config file<br/>(VAR=VALUE, possibly planted)"]
        T4["Update server responses<br/>(network MITM, error pages)"]
    end
    subgraph CTF["ctf process"]
        D1["No eval / no code paths<br/>from data"]
        D2["NUL-safe pipelines,<br/>content appended via cat"]
        D3["Whitelist + metachar<br/>rejection + perms check"]
        D4["4 validation gates +<br/>backup + inode write"]
    end
    subgraph OUTPUTS["Outputs"]
        O1["One aggregate document<br/>(md/json/jsonl/txt)"]
        O2["stderr diagnostics"]
        O3["The script itself<br/>(only via --update)"]
    end
    T1 --> D1 --> O1
    T2 --> D2 --> O1
    T3 --> D3 --> CTF
    T4 --> D4 --> O3
    CTF --> O2
```

What `ctf` is **not**: it is not a sandbox and not a parser-executor. It never interprets the content it collects — bytes flow from source files to the document through `cat`/`tail`/`sed`/`awk` appends, never through the shell's word expansion (`emit_content`, `ctf.sh:1778-1807`).

## Trust boundaries

| Boundary | Crossing | Guarantee |
|:---|:---|:---|
| Filesystem → process | File names, content, sizes, symlink targets | Names are quoted everywhere; content is appended, not interpolated; `find -print0` / `git ls-files -z` / NUL-delimited batch records make newline-in-name attacks inert |
| Config file → process | `VAR=VALUE` lines | Treated strictly as data (see below) |
| Network → process | `VERSION` file and script download | Validated before install; nothing else is ever fetched |
| Process → filesystem | The output document, temp files, backups | Only the requested output path, its directory (temps `.ctf-head.*`/`.ctf-body.*`/`.ctf-final.*`), and `--update` targets are written |

## Verified defences

### No code execution from data

- **No `eval` in the bash implementation.** The single occurrence of the string `eval` in `ctf.sh` (line 900) is inside the embedded **Perl** snippet that loads `HTTP::Tiny` for the update transport — not bash code. Verified by probe (grep over the whole file).
- Config values are assigned with `printf -v`, never expanded as code (`ctf.sh:1119`).
- **Hostile file names are inert.** The test battery and our probe created files named `with space.py`, `quo'te.py`, `dou"ble.py`, `` back`tick.py ``, `dollar$VAR.py`, `semi;colon.py`, `amp&pipe|.py`, `cmd$(touch PWNED).py`, plus names containing TAB and LF, then collected the tree: every file was collected, no canary file was created, no shell interpreted any fragment (`tests/test_safety.sh`; probe group *safety*).

### Config file is data, not code

`load_config` (`ctf.sh:1084-1123`) enforces four layers, each verified by probe:

1. **Whitelist** — only the 31 `CTF_*` variables in `CTF_CONFIG_VARS` are accepted; anything else is ignored with a warning naming the variable.
2. **Syntax** — a line must match `^([A-Za-z_][A-Za-z0-9_]*)=(.*)$`; comments (`#`, `;`), blank lines and an optional `export ` prefix are handled; everything else is ignored with a warning.
3. **Metacharacter rejection** — a value containing any of `$(`, backtick, `;`, `|`, `&`, `<`, `>`, `$` is rejected with `Config value rejected (shell metacharacters): <key>`. Probe: a config setting `CTF_TITLE=x$(touch …/PWNED)` produced the warning and **no** canary file.
4. **Permission check** — a group- or world-writable config (mode ending in `2/3/6/7` for group or other) is ignored entirely with a warning, because such a file could be planted by another local user. Verified with mode `0666`.

### Markdown injection resistance

- **Fence escape-proofing.** A fenced block in CommonMark can only be closed by a line consisting of nothing but fence characters (indented ≤ 3 spaces). `scan_file` finds the longest such run of backticks (`mb`) and tildes (`mt`) in the file; `choose_fence` emits a fence of `max+1` characters (minimum 3), choosing backticks or tildes — **whichever yields the shorter fence** (`ctf.sh:691-707`). Content therefore cannot break out of its block, no matter what it contains. Probe-verified cases: a file containing ` ``` ` is wrapped in `~~~` (3 < 4, shorter wins); a file containing 4 backticks and 5 tildes is wrapped in 5 backticks; an *indented* 3-space closer counts, matching CommonMark.
- **Display sanitisation.** A file name may legally contain LF, CR or TAB (POSIX allows any byte but `/` and NUL). Such bytes would split a Markdown heading or corrupt a TSV column, so display strings replace LF/CR with `␤` and TAB with a space (`sanitize_display`, `ctf.sh:1750-1757`). **File content is copied verbatim** — sanitisation is display-only. Probe-verified: a file named `new\nline.py` renders as `### ␤`-flattened heading while its bytes round-trip exactly.
- **Table cell escaping.** `|` inside paths is escaped as `\|` in header/summary tables (`md_escape_cell`).
- **Binary quarantine.** NUL-bearing and control-byte-dense files are skipped by default (reason `binary`), so NUL bytes cannot end up inside the Markdown document — the v3 defect D1/D2 that produced non-deterministic garbage is fixed and asserted deterministic across 8 runs (`tests/test_binary.sh`; probe).

### Output-path safety

- The **output file is never collected into itself** when it lives inside the scanned tree (`-ef` identity check, skip reason `output-file`; probe-verified on a second run).
- The tool's **own temp files are excluded** from collection (`is_own_temp_file`, `ctf.sh:808-819`) even though they are deliberately created in the output directory so the final `mv` is same-filesystem-atomic.
- **Atomic writes**: the document is assembled in `.ctf-head.*`, `.ctf-body.*`, `.ctf-final.*` and moved into place; an EXIT trap removes temps on any exit path. Probe: no temp leftovers after success.
- **Symlinked destinations are written through** (`cat > target`), never replaced by a regular file — verified: a pre-created `link.md → target.md` remains a symlink and `target.md` receives the document.
- **Permissions**: the final document gets `0666 & ~umask` (normally `0644`), fixing the v3 defect where `mktemp`'s `0600` made artefacts unreadable to CI collectors. Probe-verified `0644`.

### JSON safety

`json_escape_file` (`ctf.sh:338-364`) escapes per character (a `gsub`-based approach double-processes backslashes — the comment documents the bug it avoids) and strips C0 control characters other than `\t \n \r` via `tr`, which JSON cannot carry unescaped. Probe: `json.loads` round-trips a file containing backslashes, quotes, tabs, CRLF and a raw `\x01` — the `\x01` is gone, everything else is byte-exact.

## Self-update integrity

`--update` is the only code path where `ctf` writes executable code. Sequence (`do_update`, `ctf.sh:999-1075`, decision DR-14), every step covered by `tests/test_update.sh` and re-verified by probe against a local HTTP server:

```mermaid
flowchart TD
    A["Resolve channel<br/>(main | latest via API | ref)"] --> B["Fetch remote VERSION"]
    B --> C{"remote > local?<br/>(or --update-force)"}
    C -- no --> Z["Exit 0: already up to date"]
    C -- yes --> D["Download ctf.sh to mktemp file"]
    D --> E{"Gate 1: size >= 4096 bytes"}
    E -- fail --> X["Refuse, delete temp, exit 3<br/>installed copy untouched"]
    E -- pass --> F{"Gate 2: first line starts with #!"}
    F -- fail --> X
    F -- pass --> G{"Gate 3: bash -n parses clean"}
    G -- fail --> X
    G -- pass --> H{"Gate 4: embedded version<br/>vs remote VERSION"}
    H -- mismatch --> H2["Warn, trust the script's version"]
    H -- ok --> I["Backup: ctf.sh.bak-UTC-timestamp (cp -p)"]
    H2 --> I
    I --> J["Write THROUGH the existing inode (cat > target)<br/>so owner, mode and hard links survive"]
    J -- write fails --> K["Restore backup, exit 3"]
    J -- ok --> L["chmod saved mode; refresh siblings<br/>VERSION, ctf.ps1, ctf.bat if present"]
```

Probe results (transport resolved to `python3` in a sandbox without curl/wget):

| Scenario | Result |
|:---|:---|
| `--check-update`, newer remote | exit `3`, `local=4.1.0 remote=9.9.9 channel=main status=newer` |
| `--check-update`, unreachable port | exit `3`, `status=unreachable` |
| `--check-update`, same version | exit `0`, `status=up-to-date` |
| `--update`, valid newer script | installed; `.bak-<ts>` created; siblings `VERSION`/`ctf.ps1`/`ctf.bat` refreshed |
| Download = 6-byte file | refused (`Downloaded only N bytes — refusing (probably an error page).`) |
| Download = 5 KB of `x` (no shebang) | refused (`does not start with a shebang`) |
| Download = syntax error | refused (`fails 'bash -n'`) |
| Download = HTML error page | refused (no shebang); installed bytes unchanged |
| Target not writable | exit `3`, download kept at the temp path, manual `cp` hint printed |

> [!WARNING]
> **There is no cryptographic signature verification.** The author documents this explicitly (`docs/ANALYSIS.md`, residual limitation 7): integrity rests on the four validation gates, the backup and the transport (TLS when curl/wget/python3/perl are used). The last-resort transport — bash `/dev/tcp` — has **no TLS at all** and says so instead of failing mysteriously. For closed environments, point `CTF_UPDATE_BASE_URL` at an internal mirror and distribute checksums alongside it; or do not use `--update` and install from pinned release tarballs (`make dist` emits a `.sha256`).

## Residual risks

Honest list, from `docs/ANALYSIS.md` ("Остаточные ограничения v4") plus probe confirmation:

| # | Risk | Severity | Mitigation |
|:---|:---|:---|:---|
| 1 | A file under ~1 KiB of high-entropy data with no NUL and very few control bytes can pass binary detection and enter the document | low (≈10⁻⁵ for 100 random bytes) | `--ext`, `--binary always`, `--max-size` |
| 2 | UTF-16 sources are classified binary (they contain NUL) and skipped; no transcoding is performed | low | Convert with `iconv` before collecting |
| 3 | Self-update is content-validated, not signed (see WARNING above) | medium in hostile-network scenarios | Private mirror via `CTF_UPDATE_BASE_URL`, external checksums, or manual installs |
| 4 | `--update-channel` accepts any ref name matching `^[A-Za-z0-9._/-]+$` — a typo silently tracks a different branch | low | `--check-update` prints the resolved base URL; `-v` logs the transport |
| 5 | Collecting a tree containing secrets produces a document containing secrets — `ctf` has no redaction | by design | Use `-E`/`-I`/`--exclude-dir` and review `--dry-run` before collecting untrusted trees |

## Open defects in v4.1.0

Two findings from the external field report (`docs/field-report-2026-10-14/`) reproduce on a clean clone of v4.1.0 and are **still open**:

1. **Missing executable bit**: `ctf.sh` and `install.sh` are committed with mode `100644`. Running `./ctf.sh` from a fresh clone fails with `Permission denied` (exit `126` from the shell). The project's own `tests/test_meta.sh` fails on this (our clean-clone run: 199 checks, 1 failure). Workarounds: `bash ctf.sh …`, `make install`, or `chmod +x ctf.sh install.sh`.
2. **shellcheck SC2015 ×3** in the `--update` write path (style-severity `A && B || C` patterns). Cosmetic under `--severity=style`; behaviour is covered by tests.

Neither defect affects the collected document's correctness. See [[Troubleshooting]] for the exec-bit entry.

## OWASP mapping

| OWASP (Top 10 2021) | Surface | Status |
|:---|:---|:---|
| A03 Injection | Config values, file names, collected content | Mitigated: whitelist + metachar rejection, quoting, no eval, append-only content flow (all probe-verified) |
| A05 Security Misconfiguration | World-writable config; output permissions | Mitigated: writable-by-others config ignored; output `0666 & ~umask` |
| A08 Software and Data Integrity Failures | Self-update download | Partially mitigated: 4 validation gates, backup, inode write, TLS transports; **no signatures** |

## Hardening checklist

Practical steps for security-sensitive deployments:

```bash
# 1. Install from a pinned tag instead of using --update
git clone --branch v4.1.0 https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file && sha256sum ctf.sh   # record it

# 2. Inspect an untrusted tree before collecting
ctf --dry-run --metadata /path/to/untrusted | less     # what WOULD be collected, with hashes
ctf --stats /path/to/untrusted                          # counters and skip reasons

# 3. Air-gapped / mirrored updates only
export CTF_UPDATE_BASE_URL="https://mirror.internal/ctf"
ctf --check-update                                      # prints the resolved base

# 4. Keep config files private
chmod 600 ~/.ctfrc                                      # world-writable configs are ignored anyway

# 5. Reproducible, committable snapshots for audit trails
SOURCE_DATE_EPOCH=$(git rev-parse -q --verify HEAD^{commit} | xargs -I{} git show -s --format=%ct {}) \
  ctf --git all --metadata --no-timestamp -o snapshot.md .
```

---

## See also

- [[Self-Update Guide]] — channels, transports, rollback in operational detail
- [[Troubleshooting]] — exact error strings and fixes
- [[Architecture]] — where each defence lives in the pipeline
- [[Configuration Reference]] — the config whitelist and rejection rules
- [[Filtering and Selection]] — controlling what untrusted content is collected
