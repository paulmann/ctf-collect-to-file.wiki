# Troubleshooting

Symptom-driven reference for `ctf` v4.1.0. Every error string on this page is verbatim from the source at commit `c251daf` or was captured by running the tool; every fix was verified. Start with the diagnostic commands, then jump to the symptom that matches.

## Contents

- [First diagnostics](#first-diagnostics)
- [Exit codes](#exit-codes)
- [Permission denied on a fresh clone](#permission-denied-on-a-fresh-clone)
- [A file is missing from the output](#a-file-is-missing-from-the-output)
- [Skip-reason dictionary](#skip-reason-dictionary)
- [Collection problems](#collection-problems)
- [Output problems](#output-problems)
- [Configuration problems](#configuration-problems)
- [Self-update problems](#self-update-problems)
- [Windows problems](#windows-problems)
- [Interpreter and environment problems](#interpreter-and-environment-problems)
- [Performance problems](#performance-problems)
- [Complete message reference](#complete-message-reference)
- [See also](#see-also)

---

## First diagnostics

Four commands answer most questions without reading any further:

```bash
ctf --print-config .        # effective configuration + which optional tools were detected
ctf -v -e php ./src out.md  # [DEBUG] line for EVERY skip, with its reason
ctf --dry-run --metadata .  # TSV of what WOULD be collected (path, lang, bytes, lines, sha256/12)
ctf --stats .               # key=value counters, including skip_<reason>=N per reason
```

The produced document itself ends with a **Skip reasons** table — when a file you expected is missing, the document tells you why. `--stats` prints the same data machine-readably; note that hyphens in reason names become underscores there (`skip_too_large`, `skip_token_budget`).

## Exit codes

| Code | Meaning | First check |
|:---|:---|:---|
| `0` | Success (includes `--help`, `--version`, `--stats`, `--dry-run`, `--print-config`, and empty results without `--strict`) | — |
| `1` | Runtime error: I/O failure, permissions, missing required tool | The `[ERROR]` line on stderr names the cause |
| `2` | Usage error: unknown option, invalid value, unreadable source | Compare against [[Options Reference]]; message is verbatim |
| `3` | Update/network error — including "a newer version exists" for `--check-update` | Read the `status=` field: `newer` vs `unreachable` |
| `4` | Nothing collected and `--strict` given | `--stats` shows why everything was skipped |
| `126` | *(from the shell, not ctf)* `Permission denied` executing the script | See next section |
| `127` | *(from the shell)* script not found | Check the path / installation |

On Windows, a PowerShell **parameter-binding** failure exits `1` (not `2`); code `2` comes from the engine's own usage checks. `ctf.bat` adds exit `90` for launcher errors (engine or PowerShell not found).

## Permission denied on a fresh clone

**Symptom.**

```text
$ ./ctf.sh --version
bash: ./ctf.sh: Permission denied
```

**Cause.** `ctf.sh` and `install.sh` are committed with mode `100644` — no executable bit. This is a known open finding of the external field report (`docs/field-report-2026-10-14/`), still present in v4.1.0; the project's own `tests/test_meta.sh` fails on it (a clean-clone run in our sandbox: 199 checks, 1 failure — exactly this one).

**Fix (any one).**

```bash
bash ctf.sh --version          # run through bash — always works
chmod +x ctf.sh install.sh     # local fix (git will not remember it)
make install                   # installs a working `ctf` into ~/.local/bin
./install.sh --prefix "$HOME/.local"
```

## A file is missing from the output

Work through this checklist in order:

1. **Read the Skip reasons table** at the end of the document (or `--stats`). The reason is almost always printed there.
2. `-v` re-runs the selection printing `[DEBUG] skip (<reason>): <path>` for every rejected file.
3. Match the reason against the dictionary below.

```mermaid
flowchart TD
    A["Expected file missing"] --> B{"In --stats skip_* counters?"}
    B -- yes --> C["Look up the reason below"]
    B -- "no (not even a candidate)" --> D{"Enumeration mode?"}
    D -- "filesystem (default)" --> E["Symlink? Not enumerated without -L.<br/>Excluded dir? Pruned before descent.<br/>Beyond --max-depth? Never listed."]
    D -- "--git" --> F["git ls-files decides: ignored by .gitignore?<br/>not tracked (mode 'tracked')? submodule?"]
    D -- "--files-from" --> G["Path must be relative to SOURCE_DIR<br/>(or absolute) and exist"]
    C --> H["Fix the filter and re-run"]
```

## Skip-reason dictionary

Every value `CTF_SKIP_COUNT` can take (`select_files` + `render` + `keep_file`), what it means and how to fix it. "Stats key" is the `--stats` spelling (hyphens → underscores).

| Reason (summary table) | Stats key | Meaning | Fix |
|:---|:---|:---|:---|
| `extension` | `skip_extension` | Does not match `-e/--ext` | Check spelling; matching is case-insensitive; leading dot optional; extensionless files match only when no `-e` is given |
| `excluded-dir` | `skip_excluded_dir` | Path contains a directory name from `--exclude-dir` or the default list | `--list-default-excludes` to see the list; `--no-default-excludes` to disable; the source **root** itself is never excluded |
| `default-exclude` | `skip_default_exclude` | Matches a built-in file glob (`*.min.js`, `*.map`, lock files, `*.pyc`, `*.so`, `*.exe`, …) | `--no-default-excludes`, or `-I` cannot override it — reorder: disable defaults and re-add your own `-E` patterns |
| `exclude(<pat>)` | `skip_exclude_pat_` | Matches one of your `-E/--exclude` globs (the pattern is printed) | Remember `*` crosses `/` and the bare file name is matched too |
| `not-included` | `skip_not_included` | `-I/--include` given and nothing matched | Widen the include glob |
| `binary` | `skip_binary` | NUL byte in the first 8 KiB, or >5 % control bytes (or `file(1)` said binary) | `--binary never` to force; check the file really is text |
| `symlink` | `skip_symlink` | Symlink reached the selection phase (`--files-from`/`--git` enumeration) and `-L` was not given | `-L` to follow |
| `too-large` | `skip_too_large` | Exceeds `--max-size` | Raise or drop the limit |
| `too-small` | `skip_too_small` | Below `--min-size` | Lower or drop the limit |
| `unreadable` | `skip_unreadable` | No read permission (also warned on stderr) | Fix permissions or accept the skip |
| `missing` | `skip_missing` | Listed (e.g. via `--files-from`) but does not exist | Correct the list |
| `directory` | `skip_directory` | A directory appeared in the file list | List files, not directories |
| `non-regular` | `skip_non_regular` | Not a regular file (device, socket, broken symlink under `-L`) | Usually correct to skip |
| `temporary-file` | `skip_temporary_file` | One of ctf's own `.ctf-head/.ctf-body/.ctf-final` temps in the output directory | Correct behaviour; never collected |
| `output-file` | `skip_output_file` | The document being written (identity via `-ef`) lives inside the scanned tree | Correct behaviour — prevents self-absorption on re-runs |
| `duplicate` | `skip_duplicate` | `--dedup`: byte-identical to an already collected file | The first copy (in `--sort` order) is in the document |
| `token-budget` | `skip_token_budget` | `--budget-action drop`: the file did not fit the remaining budget | Raise `--token-budget`, change `--sort`, or use `--budget-action truncate` |

## Collection problems

**A whole directory (e.g. `src/`) produced nothing.** Check that you did not pass a filter that excludes it: `-I` is a whitelist — everything unmatched becomes `not-included`. Also verify the source root: `ctf` never excludes the root itself, even if it is named `dist`, `build` or `out` (a v3 defect fixed with `find -mindepth 1`; regression-tested).

**Non-English files were dropped in an older version.** v3 treated high bytes as binary evidence and dropped UTF-8/CP1251/KOI8-R sources. v4 counts only NUL and C0 control bytes; high bytes are ordinary text. Verified by probe with UTF-8, Latin-1, CP1251 and emoji files — all collected. If you are seeing this, you are running v3: `ctf --version`.

**UTF-16 sources are always skipped.** They contain NUL bytes, so they classify as binary — deliberately: the document is UTF-8. Convert first: `iconv -f UTF-16 -t UTF-8 file > file.utf8`.

**A small random-data file slipped into the document as "text".** Known limitation: under ~1 KiB of high-entropy bytes with no NUL and ≤5 % control characters can pass (probability ≈ 10⁻⁵ for 100 random bytes). Use `--ext` to collect only source extensions, or `--binary always` in combination with explicit `--files-from`.

**Symlinked files silently absent (filesystem mode).** By default `find` enumerates regular files only — a symlink is not a candidate and gets **no counter**. The `symlink` skip reason appears in `--files-from`/`--git` enumeration. Use `-L` to follow symlinks (verified: file symlinks and directory-symlink contents are then collected).

**`--git all` still lists `node_modules`.** `git ls-files --others` lists untracked-and-not-ignored files; if your `.gitignore` does not ignore `node_modules`, git lists it — and ctf's default excludes then drop it (`skip_excluded_dir`). Double protection, verified by probe. Add `node_modules/` to `.gitignore` to silence it at the git level.

**Everything is skipped with reason `binary`.** You passed `--binary always` (which classifies *every* file as binary — verified `collected=0`). The mode you probably want is `auto` (default) or `never`.

## Output problems

**The document uses `~~~` instead of ` ``` `.** Correct behaviour: ctf chooses the **shorter** fence. If a file contains a 3-backtick line, the backtick fence would need 4 characters while tildes need only 3 — so tildes win. Content can never break out of its fence either way.

**Headings show `␤` or flattened names.** File names containing LF/CR/TAB are flattened **for display only** (LF/CR → `␤`, TAB → space); content is verbatim. This keeps Markdown headings and TSV columns intact.

**A BOM appears inside the code block.** Source files' UTF-8 BOMs are copied verbatim unless you pass `--strip-bom`.

**JSON contains no `sha256` field.** The hash is computed only when `--dedup` or `--metadata` is active (and requires `sha256sum` or `shasum`).

**`--toc` anchors do not match in some viewers.** Anchors follow GitHub's slug rules (lowercase; backticks, dots and slashes removed; spaces → hyphens): `` ### `src/Api/Client.php` `` → `#srcapiclientphp`. GitHub resolves them correctly; simpler renderers may not.

**Estimated tokens look wrong.** They are an estimate: `ceil(bytes / 4)`, conservative for source code and **under**-estimating for CJK text. The summary always labels them "Estimated tokens" / `est_tokens`.

**Truncated file with no marker.** With `--token-budget` and the default `--budget-action truncate`, a file is cut at a line boundary only when the kept lines are fewer than the file's lines; the marker `<!-- truncated to fit the token budget -->` and the `Truncated files` counter appear then. A single-line file that "does not fit" keeps its one line whole — nothing to mark.

## Configuration problems

| Symptom (stderr, verbatim) | Cause | Fix |
|:---|:---|:---|
| `Config 'f' is group/world writable (mode 666) — ignored for safety.` | Another local user could plant values | `chmod 600 <file>` |
| `Config variable ignored (not in the CTF_* whitelist): EVIL` | Only the 31 whitelisted `CTF_*` names are accepted | Use the config-file variable names from [[Configuration Reference]] |
| `Config value rejected (shell metacharacters): CTF_TITLE` | Value contains one of `$(`, backtick, `;`, `\|`, `&`, `<`, `>`, `$` | Remove metacharacters; values are data |
| `Config line ignored (not VAR=VALUE): …` | Malformed line | One `VAR=VALUE` per line; `#`/`;` comments |
| `Config file 'f' does not exist.` / `is not readable.` | Path/permissions | Fix the path (`-c` overrides `CTF_CONFIG`) |
| Option behaves as if the config was not read | Precedence is the REVERSE of the usual: the config file is loaded AFTER argument parsing and overrides CLI options for every variable it sets (measured: `CTF_TITLE` beats `--title`) | Remove the variable from the file, or drop `-c`/`CTF_CONFIG`; `--print-config` shows the winner |
| My `--title`/`--sort`/`-F` had no effect | A config file (`-c` or `CTF_CONFIG`) sets the same variable and wins | See the row above — this is verified v4.1.0 behaviour, documented in [[Configuration Reference#precedence]] |

## Self-update problems

All messages below end with exit `3`.

| Message | Cause | Fix |
|:---|:---|:---|
| `Cannot resolve update channel 'X'.` | The `latest` channel could not resolve a release tag (API unreachable or no releases) | Use `main` or an explicit tag; check egress to `api.github.com` |
| `Cannot read <base>/VERSION — check the network, proxy or channel name.` | Remote `VERSION` missing/unreadable | Verify `CTF_UPDATE_BASE_URL`/channel; for `--check-update` this prints `status=unreachable` |
| `Downloaded only N bytes — refusing (probably an error page).` | < 4096 bytes downloaded | Mirror/proxy problem — nothing was installed |
| `Downloaded file does not start with a shebang — refusing.` | HTML error page or wrong artifact | Fix the mirror; installed copy untouched |
| `Downloaded file fails 'bash -n' — refusing to install.` | Truncated or corrupt script | Re-download; installed copy untouched |
| `Remote VERSION says X, the script embeds Y. Trusting the script.` *(warning)* | Mirror inconsistency | Informational; the script's own version wins |
| `'<path>' is not writable. The download is kept at '<tmp>'. Install manually: cp …` | No write permission on the installed script | Follow the printed `cp` hint, or reinstall with proper permissions |
| `Cannot write '<path>'. The previous version was restored.` | Disk/permission failure mid-write | Backup restored automatically; investigate disk |
| `mktemp(1) is required for a safe self-update.` | No `mktemp` | Install coreutils |
| `ctf: HTTPS requires curl, wget, python3 or perl (bash /dev/tcp has no TLS).` | Last-resort transport reached an `https://` URL | Install any of the four; or use an `http://` internal mirror deliberately |
| `--update` did nothing and ran a normal collection | `--update-force` used **without** `--update` — it is a modifier, not a command | `ctf --update --update-force` |

`--check-update` prints exactly one machine-readable line, always:

```text
local=4.1.0 remote=4.2.0 channel=main status=newer
local=4.1.0 remote=unknown channel=main status=unreachable
```

## Windows problems

Full context in [[Windows Guide]]. Quick table of the measured traps:

| Symptom | Cause | Fix |
|:---|:---|:---|
| `ctf --version` created a file named `all---version-files.md` | A bare `ctf` resolved to `ctf.ps1` on `PATH`, and PowerShell does not bind `--long-options` to script parameters — `--version` became the positional `Extension` | Use the installer's layout (only `bin\ctf.cmd` on `PATH`), or call `ctf.bat` / `pwsh -File ctf.ps1 --version` |
| A path containing `!` scanned the wrong directory silently | `cmd.exe` picked a `.bat` running under `EnableDelayedExpansion`, which strips `!` from arguments | The installer's `ctf.cmd` sets `DisableDelayedExpansion`; upstream `ctf.bat` still enables it — prefer the installed launcher |
| `--verbose` prints nothing | It binds to PowerShell's **common** `-Verbose` parameter, not the script's trace flag | Use `-v` or `-Trace` (measured: 1 debug line vs 0) |
| `-V` printed debug output instead of the version | `-V`/`-v` are the same parameter in case-insensitive PowerShell | `--version` for the version; `-v` for trace |
| `A positional parameter cannot be found that accepts argument 'out.md'` | `--ext php --output out.md` against the raw `.ps1` with wrong quoting, or engine-on-PATH resolution | Call through the launcher or `ctf.bat`; use aliases (`-o`) |
| `--files-from -` exits `2` | Stdin file lists are not supported by the port | Write the list to a temp file |
| `--config` / `--print-config` unknown | Not ported to PowerShell | Set options as parameters; see parity table in [[Windows Guide]] |
| Exit code `1` on an obvious usage error | PowerShell parameter-binding failures exit `1`; engine usage checks exit `2` | Read the PowerShell error text |
| `ctf.bat` prints `[ERROR] ctf.ps1 not found…` / exit `90` | Engine not next to the launcher and not on `PATH` | Keep `ctf.bat` and `ctf.ps1` in one directory, or run the installer |
| Git shows the whole `.ps1`/`.bat` as changed after editing | Line-ending policy: `.bat`/`.ps1` are CRLF, enforced by `.gitattributes` and CI | Do not normalise them to LF |

## Interpreter and environment problems

**`ctf: this script requires Bash; a non-bash shell was detected.`** — the script was invoked via `sh ctf.sh` or a POSIX shell. Run `bash ctf.sh …`, or install the short name `ctf` (`make install`). Exit `1`.

**`ctf: Bash 4.2 or newer is required (found 3.2.x).`** — macOS ships bash 3.2 as `/bin/bash`. Install a newer bash (e.g. via a package manager) and ensure it is first on `PATH`, or invoke `/opt/homebrew/bin/bash /usr/local/bin/ctf …`. The script deliberately avoids bash ≥ 4.3 features (no `local -n`, `wait -n`, `mapfile -d`, `${v@Q}`), so 4.2 — the CentOS/RHEL 7 baseline — is enough.

**`Required command 'awk' is not available.`** (exit `1`) — `awk` is the only hard tool dependency. `find` is required too unless every enumeration uses `--git` or `--files-from`.

**`--dedup` warns `No sha256sum/shasum found — --dedup cannot detect duplicates.`** — install either; the run continues without deduplication.

**Colours leak into a log file.** They cannot leak into the document or stdout — colour is stderr-only. On stderr, `--color never` or `NO_COLOR=1` disables it; `auto` (default) already disables colour when stderr is not a terminal.

## Performance problems

Large trees are batched (one `stat` call per batch, one `grep -IlZ`, one `awk` pass per ≤200 files; the only per-file process is `cat`). If a run feels slow:

- `--print-config .` → check `grep_IZ=1` and `stat_printf=1`; when `0`, ctf falls back to slower per-batch paths.
- Install `file(1)`? Not needed for speed — the batched `grep -IlZ` classification is the fast path; `file(1)` is consulted per file only when present.
- `-d/--max-depth` and `--exclude-dir` prune work before any file is read.
- Numbers for calibration are in [[Performance and Batching]].

## Complete message reference

Verbatim strings, grouped by emitter. `[ERROR]` → non-zero exit as noted; `[WARN]`/`[INFO]`/`[DEBUG]` never change the exit code by themselves.

| Prefix | Message | Exit |
|:---|:---|:---|
| `[ERROR]` | `Unknown option: X (try --help)` | `2` |
| `[ERROR]` | `Option X requires a value.` | `2` |
| `[ERROR]` | `Too many positional arguments (max 3: EXTENSION SOURCE_DIR OUTPUT_FILE).` | `2` |
| `[ERROR]` | `Unexpected extra argument: 'X'.` | `2` |
| `[ERROR]` | `Invalid extension 'X'. Use a simple extension without path or wildcard characters.` | `2` |
| `[ERROR]` | `--binary accepts auto\|never\|always.` · `--format accepts md\|json\|jsonl\|txt.` · `--path-style accepts rel\|abs.` · `--sort accepts path\|name\|size\|mtime.` · `--lang-style accepts fenced\|indent4\|none.` · `--budget-action accepts truncate\|drop.` · `--color accepts auto\|always\|never.` · `--git accepts tracked\|all.` | `2` |
| `[ERROR]` | `--heading-level must be between 1 and 6.` · `--max-depth must be a non-negative integer.` · `--truncate-lines must be a non-negative integer.` · `--token-budget must be a non-negative integer.` · `--update-timeout must be a non-negative integer.` · `Invalid --update-channel 'X'.` | `2` |
| `[ERROR]` | `--git requires git(1).` · `--git: 'X' is not inside a git work tree.` | `2` |
| `[ERROR]` | `Source directory 'X' does not exist or is not a directory.` · `Source directory 'X' is not readable/searchable.` · `--files-from: cannot read 'X'.` | `2` |
| `[ERROR]` | `Output file 'X' must not end with '/'.` · `Output path 'X' is a directory.` · `Invalid output file name 'X'.` · `Output directory 'X' does not exist.` · `Output directory 'X' is not writable.` · `Output path 'X' exists and is not a regular file or symlink.` · `Config file 'X' does not exist.` · `Config file 'X' is not readable.` | `2` |
| `[ERROR]` | `Required command 'awk' is not available.` · `Required command 'find' is not available.` · `Cannot resolve source directory 'X'.` · `mktemp(1) is required.` · `Cannot create a temporary file in 'X'.` · `Cannot assemble the output document.` · `Cannot write output file 'X'.` · `Cannot finalize output file 'X'.` · `Output file 'X' exists but is not writable.` | `1` |
| `[ERROR]` | all self-update messages (table above) | `3` |
| `[WARN]` | `Output file 'X' exists — overwriting.` · `Skip (unreadable): P` · `Skip (output file): P` · `Internal: sorting produced N of M entries; keeping discovery order.` · `Nothing was collected (--strict).` · config warnings (table above) · `No sha256sum/shasum found — --dedup cannot detect duplicates.` | — |
| `[INFO]` | `Found N candidate file(s) in 'DIR'.` · `After filtering: N file(s) selected.` · `Done: N file(s) written, N skipped.` · `Output → PATH (SIZE), ~N est. tokens` · `Dry run: N file(s) would be collected, N skipped.` · update progress lines | — |

---

## See also

- [[Options Reference]] — every option with defaults and validation rules
- [[Windows Guide]] — the two measured launcher traps and the option-name parity table
- [[Self-Update Guide]] — the update flow in full, including mirrors and rollback
- [[Security and Threat Model]] — open defects and residual risks in context
- [[FAQ]] — short answers to short questions
