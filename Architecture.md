# Architecture

How `ctf` v4.1.0 is built: one bash script (2 222 lines) and one PowerShell port (1 139 lines) that produce byte-identical documents, no libraries, no build step, no runtime dependencies beyond a POSIX userland. All line numbers reference `ctf.sh` at commit `c251daf`. Design rationale for every structural choice is documented by the author in `docs/DECISIONS.md` (DR-01…DR-20) — this page distils the structure; [[Design Philosophy]] covers the reasoning.

## Contents

- [Repository layout](#repository-layout)
- [The pipeline](#the-pipeline)
- [Component map](#component-map)
- [Discovery, selection, rendering](#discovery-selection-rendering)
- [Batched metadata reads](#batched-metadata-reads)
- [Function index](#function-index)
- [The PowerShell port](#the-powershell-port)
- [Test architecture](#test-architecture)
- [Continuous integration](#continuous-integration)
- [See also](#see-also)

---

## Repository layout

```text
ctf.sh             the tool (bash 4.2+, 2 222 lines, shellcheck-clean at style level)
ctf.ps1            Windows implementation (PowerShell 5.1+, 1 139 lines, CRLF)
ctf.bat            Windows launcher (68 lines, CRLF)
VERSION            single source of truth for the version, read by --update
install.sh         POSIX installer (no make required)
install-ctf.ps1    Windows installer (engine + launcher + user PATH)
Makefile           install / uninstall / test / lint / check / version / dist / clean
tests/             8 test files + runner + assertion library; no framework
docs/ANALYSIS.md   audit of v3.1.0: 20 defects with reproduction commands
docs/DECISIONS.md  20 design decisions: context, choice, cost
docs/field-report-2026-10-14/   external field report + verification tooling + raw evidence
SKILL.md           agent-facing usage and installation guide
.github/workflows/ci.yml
```

## The pipeline

`main` (`ctf.sh:2134-2214`) is a strict linear pipeline. The body is rendered **before** the header and TOC are emitted, because only then are the final counters and the rendered file list known.

```mermaid
flowchart TD
    A["parse_args<br/>options + positional slot filling"] --> B{"--list-default-excludes?"}
    B -- yes --> B1["print lists, exit 0"]
    B -- no --> C["load_config<br/>whitelist / metachars / perms"]
    C --> D{"--update or --check-update?"}
    D -- yes --> D1["self-update branch<br/>exit 0 or 3"]
    D -- no --> E["validate<br/>enums, ints, tools, source dir"]
    E --> F{"--print-config?"}
    F -- yes --> F1["print config, exit 0"]
    F -- no --> G["resolve_output<br/>default name, overwrite checks"]
    G --> H["make_temps in output dir<br/>EXIT trap cleanup"]
    H --> I["discovery<br/>find | git ls-files | files-from"]
    I --> J["batch_sizes (+ batch_mtimes if sorting by mtime)"]
    J --> K["select_files<br/>per-file filters, skip counters"]
    K --> L["sort_selection<br/>key-TAB-index tables + invariant"]
    L --> M["batch_binary + batch_scan<br/>one awk pass per batch"]
    M --> N["render<br/>budget, dedup, fences, emit per format"]
    N --> O["emit_summary → emit_header → emit_toc"]
    O --> P{"--stats?"}
    P -- yes --> P1["print_stats, exit 0"]
    P -- no --> Q["finalize_output<br/>stdout | write-through symlink | mv + chmod"]
    Q --> R{"--strict and nothing collected?"}
    R -- yes --> R1["exit 4"]
    R -- no --> S["exit 0"]
```

## Component map

| Lines | Component | Responsibility |
|:---|:---|:---|
| 38–51 | Interpreter guard | Refuse non-bash shells and bash < 4.2 (exit `1`) |
| 53–70 | Strict mode & constants | `set -euo pipefail`, `LC_ALL=C`, exit-code constants, version, repo coordinates, `CTF_UPDATE_BASE_URL` override |
| 75–95 | Default excludes | 49 directory names + 22 file globs (readonly arrays) |
| 100–121 | Logging | `die/die2/die3` (exit 1/2/3), `info/warn` (quiet-aware), `verb` (verbose-only); colours stderr-only |
| 123–222 | `usage` | The complete help text |
| 223–323 | Utilities | `parse_size`, `human_size` (round-half-away-from-zero), `stat_*` with GNU→BSD→`wc` fallbacks, `version_gt` (dotted numeric), `glob_match` (`[[ $2 == $1 ]]` unquoted pattern) |
| 325–373 | JSON & time | `json_escape_str`, `json_escape_file` (per-char awk; strips C0 except `\t\n\r`), `now_stamp` (`SOURCE_DATE_EPOCH` aware) |
| 375–446 | Capability detection | `CTF_HAVE_*` flags incl. a live probe of `grep -IlZ` (with a real NUL byte) and `find -mindepth` |
| 448–485 | Configuration state | All defaults in one block; `NO_COLOR` handling |
| 487–583 | `map_lang` | Special file names, then ~90-extension table, then safe fallback |
| 606–648 | `is_binary` | `file(1)` verdict if present; else single `od\|awk` pass: NUL or >5 % control bytes |
| 650–707 | `scan_file`, `choose_fence` | One awk pass → `lines mb mt bsum ctrl`; fence = shortest of (longest backtick run + 1) / (longest tilde run + 1), min 3 |
| 710–789 | Discovery | `discover_find` (`-mindepth 1`, prune-before-descent, `-print0`), `discover_git`, `discover_files_from` (NUL auto-detect) |
| 791–863 | Filtering | `build_exclude_dir_globs` (post-filter for git/files-from), `is_own_temp_file`, `keep_file` (ordered: exclude-dir → default globs → user excludes → includes), `ext_match` |
| 865–957 | HTTP | `http_detect` chain, `http_get` per transport, `http_get_bash_tcp` (HTTP/1.0, ≤5 redirects, explicit no-TLS refusal) |
| 960–1075 | Self-update | `update_base_url` (`latest` via releases API), `remote_version`, `do_check_update`, `do_update` (4 validation gates, backup, inode write, siblings) |
| 1080–1166 | Config file | `CTF_CONFIG_VARS` whitelist (31), `load_config` (perms check, metachar rejection, `printf -v`), `print_config` |
| 1172–1300 | `parse_args` | Every long option in both `--opt val` and `--opt=val` forms; `--` terminator; positional slot filling |
| 1302–1408 | `validate`, `resolve_output` | One validation pass; default output naming and every writability check |
| 1411–1609 | Batching | Size/mtime/binary/scan caches; batch caps 200 files / 90 000 argv bytes |
| 1611–1720 | Selection & sort | `skip_count`, `select_files` (13 skip reasons), `sort_key` (TAB/LF/CR→space), `sort_selection` (4 sort modes + invariant fallback) |
| 1723–1776 | Temps & display | EXIT-trap cleanup; `md_escape_cell`, `sanitize_display`, `heading_marks`, `md_anchor` |
| 1778–1953 | Emitters | `emit_content` (BOM/line-numbers/indent/truncate paths), `emit_header`, `emit_toc`, `emit_file_md`, `emit_summary`, `print_stats` |
| 1955–2103 | `render` | The per-file loop: identity checks → binary → dedup → scan → budget → format emission |
| 2105–2131 | `finalize_output` | stdout / symlink write-through / `mv` + `chmod 0666&~umask` |
| 2216–2222 | Source guard | `BASH_SOURCE == $0` → run `main`; tests `source` the script to call internals directly |

## Discovery, selection, rendering

Three cleanly separated phases, each with its own data structure:

1. **Discovery** fills `CTF_FILES` with absolute, NUL-delimited paths. Three mutually exclusive sources: filesystem walk (`find`), git enumeration, or explicit lists (`--files-from`). Pruning of excluded directories happens here in filesystem mode (before descent — a large `node_modules` costs nothing).
2. **Selection** (`select_files`) applies per-file filters in a fixed order, counting every rejection by reason into `CTF_SKIP_COUNT`: directory → missing → symlink → non-regular → unreadable → own temp file → extension → keep_file (exclude-dir, default globs, user excludes, includes) → too-large → too-small. Survivors land in `CTF_KEPT`/`CTF_KEPT_REL`, then `sort_selection` reorders them through temporary `key⇥index` tables (TAB/LF/CR inside keys are replaced by spaces; the invariant "output count = input count" is asserted, with discovery-order fallback and a warning).
3. **Rendering** (`render`) walks the sorted selection once: identity checks against the output file and own temps (`-ef`), cached binary verdict, optional SHA-256 (dedup/metadata), cached scan record, token-budget arithmetic, fence and language-tag computation, and format-specific emission into `CTF_TMP_BODY`.

`render` also handles three more skip reasons: `output-file`, `binary`, `duplicate`, `token-budget` — which is why the summary can only be emitted afterwards.

## Batched metadata reads

Process creation dominates runtime on large trees: per-file `stat` + `od|awk` + `awk` costs three to four forks (~20 ms/file measured by the author in a container). Section 15b batches all of it (`ctf.sh:1411-1609`):

| Batch | Mechanism | Fills |
|:---|:---|:---|
| Sizes | one `stat --printf '%s\t'` per batch (GNU), per-file fallback otherwise | `CTF_SIZE_CACHE` |
| Mtimes | batched `stat` when sorting by mtime | `CTF_MTIME_CACHE` |
| Binary classification | one `grep -IlZ` per batch when the live capability probe succeeded; else `od\|awk` chunks | `CTF_TEXT_CACHE` |
| Line/fence/byte scan | one multiplexed `awk` pass per batch (all files' records in one invocation) | `CTF_SCAN_CACHE` |

Batch caps: `CTF_BATCH_FILES=200`, `CTF_BATCH_ARGV_BYTES=90000`. Batch records are NUL-separated with **numbers first and the path last** (DR-06), because a path may legally contain TAB, space or newline — but never NUL. After batching, the only remaining per-file process is the `cat` that copies content; hot-path helpers return values through globals (`CTF_RET*`) instead of command substitution, so no subshell is forked per file. Batched output is byte-identical to unbatched (asserted by the determinism tests). See [[Performance and Batching]].

## Function index

Quick jump table for readers of the source (all in `ctf.sh`):

| Function | Line | Returns via |
|:---|:---|:---|
| `ctf_self_path` | 64 | stdout |
| `usage` | 123 | stdout |
| `parse_size` / `human_size` | 223 / 246 | stdout |
| `stat_size` / `stat_mtime` / `stat_mode` | 263 / 274 / 283 | stdout |
| `version_gt` | 291 | exit status |
| `glob_match` | 310 | exit status |
| `sha256_of` | 313 | stdout (strips GNU escape-mode `\` prefix) |
| `json_escape_str` / `json_escape_file` | 325 / 338 | stdout |
| `now_stamp` | 366 | stdout |
| `map_lang` | 487 | `CTF_RET_LANG` |
| `is_binary` | 610 | exit status (0 = binary) |
| `scan_file` | 663 | stdout `lines mb mt bsum ctrl` |
| `choose_fence` | 691 | `CTF_RET_FENCE` |
| `discover_find` / `discover_git` / `discover_files_from` | 710 / 741 / 759 | appends `CTF_FILES` |
| `is_own_temp_file` | 808 | exit status |
| `keep_file` | 821 | exit status + `CTF_DROP_REASON` |
| `ext_match` | 848 | exit status |
| `http_detect` / `http_get` / `http_get_bash_tcp` | 865 / 874 / 914 | stdout / exit status |
| `update_base_url` / `remote_version` | 960 / 970 | stdout |
| `do_check_update` / `do_update` | 977 / 999 | exit status |
| `load_config` / `print_config` | 1084 / 1125 | side effects / stdout |
| `parse_args` | 1189 | globals |
| `validate` / `resolve_output` | 1302 / 1354 | globals / exit |
| `batch_sizes` / `batch_mtimes` / `batch_binary` / `batch_scan` | 1448 / 1468 / 1492 / 1553 | cache arrays |
| `select_files` / `sort_selection` | 1627 / 1669 | `CTF_KEPT` / `CTF_SELECTED` |
| `make_temps` / `ctf_cleanup` | 1731 / 1723 | globals / trap |
| `sanitize_display` / `md_anchor` | 1750 / 1764 | `CTF_RET` |
| `emit_content` / `emit_header` / `emit_toc` / `emit_file_md` / `emit_summary` / `print_stats` | 1778 / 1809 / 1846 / 1863 / 1899 / 1935 | temp files / stdout |
| `render` | 1955 | temp body |
| `finalize_output` | 2105 | the document |
| `main` | 2134 | exit code |

The `CTF_RET*` convention (return through a global, not a subshell) is deliberate: one command substitution per file costs one fork, which on a 10 000-file tree is seconds of pure overhead (source comment at `ctf.sh:1617-1619`).

## The PowerShell port

`ctf.ps1` mirrors the pipeline one-to-one with idiomatic PowerShell (function index from the param block at `ctf.ps1:52-105` and definitions through line 776):

| Concern | bash | PowerShell |
|:---|:---|:---|
| Options | `parse_args` case-switch | `param()` block with `[Alias()]` declarations; `ValidateSet`/`ValidateRange` attributes do enum/int validation |
| Language tags | `map_lang` | `Get-LanguageTag` (:282) |
| Binary detection | `is_binary` | `Test-BinaryFile` (:336) |
| Fence scan/choice | `scan_file` + `choose_fence` | `Get-FenceStats` (:365) + `Get-Fence` (:406) |
| Content copy | `cat`/`tail`/`sed` appends | `Read-TextContent` (:415) — bytes decoded explicitly as UTF-8 (Get-Content defaults differ between 5.1 and 7.x) |
| JSON escaping | awk per-char | `ConvertTo-JsonString` (:426) |
| Sorting | `sort -t TAB` byte order (`LC_ALL=C`) | `StringComparer.Ordinal` (culture-independent; DR-17) |
| Anchors | `md_anchor` | `Get-MdAnchor` (:466) |
| Self-update | `do_check_update`/`do_update` | `Invoke-CheckUpdate` (:565)/`Invoke-SelfUpdate` (:589) |
| Output write | temp + `mv`, `chmod` | temp + move; UTF-8 **without BOM**, explicit LF — so documents are byte-identical to the bash output |
| Verbosity | `--verbose` | `-Trace` (alias `-v`); see [[Windows Guide]] for the `--verbose` no-op trap |

Constraints: Windows PowerShell 5.1 compatible by decision — no ternary operator, no `??`, no `-AsHashtable`, no PS7-only cmdlets, and deliberately **no `#Requires` directive** (README §10.4). Parity is enforced by `tests/test_parity.sh`: 21 option combinations compared byte-for-byte (except the tool-name line), `--stats` compared, and all 43 portable long options asserted to bind without `MetadataError`. Not ported: `-c/--config`, `--print-config`, `--files-from -` (stdin). The default-exclude lists differ slightly (the port adds `bin\Debug`, `bin\Release`, `*.obj`, `*.pdb`; lacks seven bash-only directory names and `Gemfile.lock`) — full delta in [[Windows Guide]].

`ctf.bat` (68 lines) is a thin launcher: locate `ctf.ps1` (next to itself, then `%~dpn0.ps1`, then `PATH`), prefer `pwsh` over `powershell`, switch the console to UTF-8 (`chcp 65001`) and restore the old code page on exit, forward `%*` and the exit code; launcher errors exit `90`. The previous BAT+PowerShell polyglot that extracted its payload with `more +N` was removed in 4.0.0 (it corrupted long lines and non-ASCII text).

## Test architecture

Eight bash test files, no framework, no network, no root (`tests/`):

```text
run_tests.sh   runner: --filter NAME, --verbose, --keep-tmp; CTF= and PWSH= overrides
lib.sh         assertions (assert_eq/ne/rc/contains/not_contains/file_exists/file_missing/match),
               fixture helpers, ctf_run → CTF_OUT/CTF_ERR/CTF_RC, ctf_stats → STAT[]
test_cli.sh      options, positional forms, exit codes
test_collect.sh  extensions, excludes, symlinks, depth, size, git, --files-from
test_binary.sh   binary detection: determinism (8 identical runs) and false positives
test_output.sh   document structure, fences, formats, TOC, budget, BOM
test_safety.sh   atomic writes, hostile file names, config file, temp hygiene
test_update.sh   self-update end-to-end against a local HTTP server (OS-assigned port)
test_parity.sh   ctf.sh vs ctf.ps1: byte-identical output and CLI parity (needs pwsh)
test_meta.sh     versions, shellcheck, bash-4.2 source guard, exec bit, docs consistency
```

The tests `source` `ctf.sh` (possible because of the source guard) and call internal functions directly where black-box testing would be wasteful. README documents 243 assertions; the executed count depends on the environment (skips: shellcheck, pwsh parity, root-only permission checks). A clean-clone run in our research sandbox executed 199 checks with 1 failure — the known exec-bit defect (see [[Troubleshooting]]).

## Continuous integration

`.github/workflows/ci.yml` runs six jobs on push/PR:

| Job | Runs on | Checks |
|:---|:---|:---|
| shellcheck | ubuntu | `shellcheck --severity=style` on `ctf.sh`, `install.sh`, all test scripts |
| bash-syntax | ubuntu | `bash -n` on every `.sh` |
| tests | ubuntu + macos matrix | full suite (`--verbose`); on ubuntu `PWSH=/usr/bin/pwsh` enables the byte-parity test |
| version-consistency | ubuntu | `VERSION` == `ctf.sh` constant == CHANGELOG entry == README badge |
| powershell | ubuntu | parse `ctf.ps1` with the PowerShell parser + parity checks |
| line-endings | ubuntu | `.bat`/`.ps1` are CRLF; `.sh`/`Makefile`/`.gitattributes` are LF |

bash 4.2 compatibility is checked **statically** (test_meta greps for `local -n`, `wait -n`, `mapfile -d`, `${v@Q}`) — CI does not install bash 4.2 itself.

---

## See also

- [[Design Philosophy]] — the DR-01…DR-20 rationale behind this structure
- [[Performance and Batching]] — measurements and tuning
- [[Security and Threat Model]] — where each defence lives in the pipeline
- [[Windows Guide]] — the port's traps and parity table in operational terms
- [[Options Reference]] — the CLI surface the pipeline exposes
