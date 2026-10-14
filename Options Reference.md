# Options Reference

Complete reference for every command-line option, environment variable and exit code of `ctf` v4.1.0 (bash implementation, `ctf.sh`). Every behaviour on this page was verified by executing the tool at commit `c251daf`; Windows-specific differences are collected in [[Windows Guide]].

## Contents

- [Synopsis](#synopsis)
- [Option syntax conventions](#option-syntax-conventions)
- [Positional arguments and slot filling](#positional-arguments-and-slot-filling)
- [Collection options](#collection-options)
- [Output options](#output-options)
- [Behaviour options](#behaviour-options)
- [Self-update options](#self-update-options)
- [Environment variables](#environment-variables)
- [Exit codes](#exit-codes)
- [Validation and exact error messages](#validation-and-exact-error-messages)
- [See also](#see-also)

---

## Synopsis

```bash
ctf [OPTIONS] [EXTENSION] [SOURCE_DIR] [OUTPUT_FILE]
```

The three positional arguments preserve the v1–v3 invocation form and are equivalent to `--ext`, the source directory and `--output`. When options and positional arguments are mixed, the slot-filling rules below decide what is what.

## Option syntax conventions

| Convention | Example | Notes |
|:---|:---|:---|
| Short form | `-e php` | Single dash, value as the next argument |
| Long form | `--ext php` | Value as the next argument |
| `=` form | `--ext=php` | Accepted for every long option that takes a value |
| Repeatable | `-e php -e js` | `-e/--ext`, `-E/--exclude`, `-I/--include`, `--exclude-dir`, `--files-from` accumulate |
| Comma lists | `-e php,js,ts` | `-e/--ext` and `--exclude-dir` also split on commas |
| `--` terminator | `ctf -- src out.md` | Everything after `--` is treated as positional |
| Unknown option | `--bogus` | Fails with exit `2`: `Unknown option: --bogus (try --help)` |

Flags (switches) such as `--toc`, `--dedup`, `--strict` take no value. Options that require one fail with exit `2` and the message `Option --ext requires a value.` when the value is missing.

## Positional arguments and slot filling

Positional arguments fill the slots `EXTENSION`, `SOURCE_DIR`, `OUTPUT_FILE` — in that order, but **only slots that no option has already filled**, and an argument that names an existing directory is always taken as `SOURCE_DIR` (`ctf.sh:1264-1299`):

| Invocation | Extension | Source | Output |
|:---|:---|:---|:---|
| `ctf php ./src out.md` | `php` | `./src` | `out.md` |
| `ctf -e php ./src` | `php` (option) | `./src` (existing dir) | default name |
| `ctf ./src` | — (all text files) | `./src` | default name |
| `ctf -e php -o out.md ./src` | `php` (option) | `./src` | `out.md` (option) |
| `ctf -- src out.md` | — | `src` | `out.md` |

Additional verified rules:

- More than three positional arguments fail with exit `2`: `Too many positional arguments (max 3: EXTENSION SOURCE_DIR OUTPUT_FILE).`
- A positional `*` or `.*` does **not** fill the extension slot — it means "every text file" and the slot stays empty.
- A positional argument that is not an existing directory goes to the extension slot first. `ctf /nonexistent` therefore fails with `Invalid extension '/nonexistent'. Use a simple extension without path or wildcard characters.` (exit `2`), not with a missing-directory error. Use `ctf -e php /nonexistent` to get `Source directory '/nonexistent' does not exist or is not a directory.`

> [!NOTE]
> Default output names (when `-o/--output` is absent): one extension → `all-<ext>-files.md`; several → `all-<ext1>-<ext2>-files.md`; none → `All-Project-Files.md`. The suffix follows `--format` (`.json`, `.jsonl`, `.txt`).

## Collection options

| Option | Default | Meaning | Verified behaviour notes |
|:---|:---|:---|:---|
| `-e`, `--ext LIST` | *(all text files)* | Comma-separated extensions; repeatable | Leading dots optional (`.php` = `php`); matching is case-insensitive; a file with no extension matches only when the ext list is empty. Extensions containing `/`, spaces or wildcard characters are rejected (exit `2`). |
| `-E`, `--exclude GLOB` | *(none)* | Exclude matching paths; repeatable | Bash pattern syntax: `*` crosses `/`. Matched against the relative path **and** the bare file name. Skip reason: `exclude(<pattern>)`. |
| `-I`, `--include GLOB` | *(keep all)* | Keep only matching paths; repeatable | Same matching as `--exclude`; anything not matched is skipped with reason `not-included`. |
| `--exclude-dir NAME` | *(none)* | Exclude a directory name at any depth; repeatable, comma-separated | Pruned by `find` before descent in filesystem mode (a large `node_modules` costs nothing); in `--git`/`--files-from` modes filtered afterwards. Skip reason: `excluded-dir`. |
| `--no-default-excludes` | off | Do not apply the built-in VCS/dependency/build excludes | Verified: `node_modules` content reappears as candidates. See [[Filtering and Selection]] for the full lists. |
| `--list-default-excludes` | — | Print the built-in exclude lists and exit `0` | Prints `Default excluded directories (49):` and `Default excluded file globs (22):` in v4.1.0. |
| `-d`, `--max-depth N` | `0` (unlimited) | Maximum depth below `SOURCE_DIR` | Passed to `find -maxdepth`; must be a non-negative integer. Files below the depth never become candidates (no skip counter). |
| `-L`, `--follow` | off | Follow symlinks | Without it, `find` does not enumerate symlinks at all in filesystem mode — a symlinked file is *not a candidate* (see the alert below). With `-L`, symlinked files and directory-symlink contents are collected. |
| `--max-size SIZE` | *(none)* | Skip files larger than `SIZE` | `SIZE` = bytes with optional `K`/`M`/`G`/`T` suffix (case-insensitive; `KiB`-style suffixes tolerated). Binary units: `1K` = 1024. Skip reason: `too-large`. |
| `--min-size SIZE` | *(none)* | Skip files smaller than `SIZE` | Same syntax. Skip reason: `too-small`. |
| `--files-from FILE` | *(none)* | Take the file list from `FILE` (`-` = stdin) | Newline- or NUL-separated (auto-detected by scanning the first 64 KiB for NUL bytes); relative paths resolve against `SOURCE_DIR`; absolute paths used as-is. |
| `--git MODE` | *(filesystem walk)* | Enumerate with git instead of `find` | `tracked` = `git ls-files --cached`; `all` = tracked + untracked, honouring `.gitignore`. Outside a git work tree: exit `2` with `--git: '<dir>' is not inside a git work tree.` |
| `--binary MODE` | `auto` | Binary detection mode | `auto` = heuristic (see below); `never` = collect everything including NUL bytes; `always` = skip every file (verified: `collected=0`). |

> [!IMPORTANT]
> Symlink reporting depends on the enumeration mode. With the default filesystem walk, symlinked files are **not enumerated at all** — they appear in no counter. The `skip_symlink` counter (README §6: "never silently") applies to `--files-from` and `--git` enumeration, where symlink paths reach the selection phase and are reported. Verified by probe; the repository's own `tests/test_collect.sh` asserts `skip_symlink` via `--files-from`.

Binary detection in `auto` mode uses two signals over the first 8192 bytes (`CTF_BINARY_SCAN_BYTES`): any NUL byte → binary; more than 5 % (`CTF_BINARY_CTRL_PCT`) C0 control bytes (excluding `\t \n \v \f \r`, including DEL) → binary. High bytes (≥ 0x80) are **not** evidence of binary — UTF-8, CP1251, KOI8-R, Latin-1 and emoji sources are collected (verified). When `file(1)` is installed, its `--mime-encoding` verdict is consulted first.

## Output options

| Option | Default | Meaning | Verified behaviour notes |
|:---|:---|:---|:---|
| `-o`, `--output FILE` | see naming rules | Destination document; `-` writes to stdout | With `-`, the document goes to stdout and **nothing else** does — all `[INFO]` lines stay on stderr, so piping is clean. A trailing `/`, a directory target, a missing or unwritable output directory all fail with exit `2`. |
| `-F`, `--format FMT` | `md` | `md`, `json`, `jsonl`, `txt` | Aliases accepted: `markdown` → `md`, `text` → `txt`. Anything else: exit `2`. See [[Output Formats]]. |
| `--heading-level N` | `3` | Markdown heading level for file paths | Integer 1–6; other values exit `2`. The document title is rendered two levels above the file headings (minimum 1). |
| `--path-style STYLE` | `rel` | `rel` or `abs` paths in headings | `abs` prints the fully resolved absolute path. |
| `--sort KEY` | `path` | `path`, `name`, `size`, `mtime` | `size` and `mtime` sort **descending**; ties break on path, then discovery index, so the order is deterministic. `name` sorts by basename. |
| `--title TEXT` | `Project Source Code Aggregate` | Document title | Rendered in the header block (md: as a heading; txt: as the first line). |
| `--no-header` | off | Omit the metadata header | |
| `--no-summary` | off | Omit the trailing summary | |
| `--no-timestamp` | off | Omit the generation timestamp | Makes output byte-reproducible; see [[Reproducibility and CI]]. |
| `--toc` | off | Table of contents with GitHub-compatible anchors | md format only. Anchors follow GitHub's slug rules (lowercase, backticks and punctuation removed, spaces → hyphens). |
| `--metadata` | off | Per-file HTML comment | `<!-- 4096 bytes · 120 lines · 4.0 KiB · sha256:a1b2c3d4e5f6 -->` — the hash is the first 12 hex digits of SHA-256. Requires `sha256sum` or `shasum`; without them the hash part is omitted. Also enables the `sha256` field in JSON output. |
| `--line-numbers` | off | Prefix every content line with its number | Format `%6d| ` (six-character right-aligned number, pipe, space). |
| `--lang-style STYLE` | `fenced` | `fenced`, `indent4`, `none` | `indent4` indents content by four spaces and emits no fences; `none` emits content verbatim with no fences. |
| `--strip-bom` | off | Remove a leading UTF-8 BOM per file | Detected via the first three bytes `EF BB BF`. Without the flag the BOM is copied verbatim (verified). |
| `--truncate-lines N` | `0` (all) | Keep at most `N` content lines per file | Interacts with the token budget: the stricter of the two wins per file. |
| `--token-budget N` | `0` (off) | Estimated token budget for the whole document | Estimate = `ceil(bytes / 4)`. Files are taken in `--sort` order until the budget is exhausted. See [[Token Budgets and LLM Context]]. |
| `--budget-action A` | `truncate` | What to do with a file that does not fit | `truncate` cuts at a line boundary and marks the file with `<!-- truncated to fit the token budget -->` (counter `truncated_files`); `drop` skips it (counter `budget_dropped`, skip reason `token-budget`). |
| `--dedup` | off | Emit byte-identical files once | Requires `sha256sum` or `shasum`; duplicates get skip reason `duplicate` and counter `duplicates`. |

## Behaviour options

| Option | Default | Meaning | Verified behaviour notes |
|:---|:---|:---|:---|
| `-n`, `--dry-run` | off | Print the selection as TSV; write nothing | One row per file: `path⇥lang⇥bytes⇥lines⇥sha256/12` (the hash column is populated only with `--dedup` or `--metadata`). No document is written. |
| `--stats` | off | Print `key=value` statistics and exit | Keys in order: `candidates`, `collected`, `skipped`, `source_bytes`, `est_tokens`, `truncated_files`, `budget_dropped`, `duplicates`, then `skip_<reason>=N` per reason. In stats keys, hyphens in reasons become underscores (`skip_token_budget`, `skip_too_large`), while the Markdown summary table shows the raw hyphenated form. |
| `--strict` | off | Exit `4` when nothing was collected | Without it, an empty result is a successful run (exit `0`). |
| `-c`, `--config FILE` | `$CTF_CONFIG` | Read `VAR=VALUE` defaults from `FILE` | Data, never code: `CTF_*` whitelist, metacharacter rejection, world-writable files ignored. Full rules in [[Configuration Reference]]. |
| `--print-config` | — | Show the effective configuration and detected tools, then exit `0` | Runs after validation, so it also surfaces invalid settings as errors. The `tools` lines show which optional binaries were detected. |
| `-q`, `--quiet` | off | Errors only on stderr | Suppresses `[INFO]` and `[WARN]` lines. |
| `-v`, `--verbose` | off | Debug output on stderr | `[DEBUG]` lines including **every skip and its reason**, the `find`/`git` command lines, and the chosen HTTP transport. |
| `--color WHEN` | `auto` | `auto`, `always`, `never` | Colours go to **stderr only** — the document and stdout are never polluted. `auto` colours only when stderr is a terminal. `NO_COLOR` (any value) sets the default to `never`. |
| `-h`, `--help` | — | Help text, exit `0` | |
| `-V`, `--version` | — | Print `ctf v4.1.0`, exit `0` | On Windows (PowerShell port) `-V` means `--verbose`; use `--version` there. See [[Windows Guide]]. |

## Self-update options

| Option | Default | Meaning | Verified behaviour notes |
|:---|:---|:---|:---|
| `--check-update` | — | Query the remote and report | Prints one machine-readable line: `local=4.1.0 remote=4.2.0 channel=main status=up-to-date\|newer\|unreachable`. Exit `0` when up to date; exit `3` both when a newer version exists **and** when the remote is unreachable — read `status=` to tell them apart. |
| `--update` | — | Download and install a newer version over this script | Full validation and rollback semantics in [[Self-Update Guide]]. |
| `--update-channel CH` | `main` | `main`, `latest`, or any branch/tag | `latest` resolves through the GitHub releases API (`api.github.com`); anything else is used as a git ref in the raw URL. Must match `^[A-Za-z0-9._/-]+$`. |
| `--update-force` | off | Reinstall even when the version is identical | **A modifier of `--update`, not a command**: `--update-force` alone performs a normal collection run. Always combine: `ctf --update --update-force`. |
| `--update-timeout S` | `15` | Per-request timeout in seconds | Non-negative integer. |

## Environment variables

| Variable | Default | Meaning |
|:---|:---|:---|
| `CTF_CONFIG` | *(none)* | Default configuration file; `--config` overrides it |
| `NO_COLOR` | *(unset)* | Any value disables colours (unless `--color always` is given explicitly) |
| `SOURCE_DATE_EPOCH` | *(unset)* | Unix timestamp used instead of "now" — reproducible builds |
| `CTF_UPDATE_CHANNEL` | `main` | Default update channel |
| `CTF_UPDATE_TIMEOUT` | `15` | Default per-request timeout, seconds |
| `CTF_UPDATE_BASE_URL` | `https://raw.githubusercontent.com/paulmann/ctf-collect-to-file` | Download root override: internal mirror, air-gapped artifact store, or a test server |
| `CTF_BINARY_SCAN_BYTES` | `8192` | Bytes inspected by the fallback binary scan |
| `CTF_BINARY_CTRL_PCT` | `5` | Control-byte percentage above which a file is binary |

## Exit codes

| Code | Meaning | Typical triggers (exact strings in [[Troubleshooting]]) |
|:---|:---|:---|
| `0` | Success | Includes `--help`, `--version`, `--print-config`, `--list-default-excludes`, `--stats`, `--dry-run`, and empty results **without** `--strict` |
| `1` | Runtime error | I/O failure, unreadable output file, missing `awk`/`find`/`mktemp`, cannot resolve directories |
| `2` | Usage error | Unknown option, invalid value, missing argument value, unreadable or missing source directory, too many positional arguments |
| `3` | Update or network error | `--check-update` (newer exists *or* unreachable), any `--update` failure |
| `4` | Nothing collected with `--strict` | Empty selection |

> [!TIP]
> `--check-update` is designed as a CI gate: exit `3` means "the installed version is not confirmed current" — either an update exists or the lookup failed. `ctf --check-update && echo "up to date" || echo "check the status= field"`.

## Validation and exact error messages

All validation happens in one pass (`validate`, `ctf.sh:1302-1352`) before any file is touched. The most common messages, verbatim:

```text
Unknown option: --bogus (try --help)
Option --ext requires a value.
Too many positional arguments (max 3: EXTENSION SOURCE_DIR OUTPUT_FILE).
Unexpected extra argument: 'x'.
Invalid extension 'a/b'. Use a simple extension without path or wildcard characters.
--binary accepts auto|never|always.
--format accepts md|json|jsonl|txt.
--path-style accepts rel|abs.
--sort accepts path|name|size|mtime.
--lang-style accepts fenced|indent4|none.
--budget-action accepts truncate|drop.
--heading-level must be between 1 and 6.
--max-depth must be a non-negative integer.
--token-budget must be a non-negative integer.
--color accepts auto|always|never.
--git accepts tracked|all.
--git requires git(1).
Source directory '/nope' does not exist or is not a directory.
Source directory '/root-only' is not readable/searchable.
--files-from: cannot read 'missing.txt'.
Output file 'out/' must not end with '/'.
Output path '/tmp' is a directory.
Output directory '/nope' does not exist.
Output directory '/proc' is not writable.
```

Error output format: `[ERROR] <message>` on stderr, coloured red when colours are on. Warnings use `[WARN]`, informational lines `[INFO]`, debug lines `[DEBUG]`.

---

## See also

- [[Usage Guide]] — recipes that combine these options
- [[Output Formats]] — what each `--format` produces, field by field
- [[Filtering and Selection]] — excludes, includes, git modes, skip reasons
- [[Configuration Reference]] — config-file equivalents of these options
- [[Troubleshooting]] — every exit code and error string with fixes
- [[Windows Guide]] — option-name differences in the PowerShell port
