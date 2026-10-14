# Configuration Reference

`ctf` is configured three ways: command-line options (highest precedence), a `VAR=VALUE` configuration file, and a handful of environment variables. The config file is treated **strictly as data** — whitelisted variables only, shell metacharacters rejected, no `eval` anywhere in the bash code. This page is the complete reference: every variable, every rule, every rejection message, all verified by execution at commit `c251daf`.

## Contents

- [Precedence](#precedence)
- [Configuration file](#configuration-file)
- [The variable whitelist](#the-variable-whitelist)
- [Security rules for config values](#security-rules-for-config-values)
- [Environment variables](#environment-variables)
- [Inspecting the effective configuration](#inspecting-the-effective-configuration)
- [Examples](#examples)
- [See also](#see-also)

---

## Precedence

> [!WARNING]
> **The config file overrides command-line options — the opposite of the usual convention.** `main` calls `parse_args` first and `load_config` second (`ctf.sh:2136,2144`), and `load_config` assigns every whitelisted variable it finds unconditionally (`printf -v`, `ctf.sh:1119`). README §4 calls the file "VAR=VALUE **defaults**", but measured behaviour says otherwise:
>
> ```bash
> $ cat t.cfg
> CTF_TITLE=CfgTitle
> CTF_FORMAT=md
> $ ctf -c t.cfg --title CliTitle --no-timestamp -o out.md s && head -1 out.md
> # CfgTitle          ← config won over --title
> ```
>
> Same for `CTF_SORT=size` vs `--sort name` (measured: document came out size-sorted). Practical rule: **when a config file is active (via `-c` or `CTF_CONFIG`), any variable it sets is final.** Options the file does *not* mention still work normally. `--print-config` shows the merged result — use it whenever something "ignores" your flag.

```mermaid
flowchart LR
    A["Built-in defaults<br/>(ctf.sh:448-485)"] --> B["Command-line options<br/>(parse_args)"]
    B --> C["Config file<br/>(load_config — wins)"]
    C --> D["Effective configuration<br/>(--print-config shows it)"]
```

- Defaults are set in one block (`ctf.sh:448-485`) — the Default column below quotes it.
- Two environment variables feed the defaults directly: `CTF_CONFIG` (default config-file path) and `CTF_UPDATE_CHANNEL`/`CTF_UPDATE_TIMEOUT` (default channel/timeout). `NO_COLOR` flips the colour default to `never`.
- Positional-argument slots keep one protection: an explicit `CTF_SRC_DIR` in the config sets the same "slot filled" flag (`CTF_SRC_SET`, `ctf.sh:1120-1121`), but it is applied *after* positional filling, so a config `CTF_SRC_DIR` also overrides a positional source directory.

## Configuration file

Plain `VAR=VALUE` lines — no code, no sections, no includes:

```ini
# ~/.ctfrc — plain VAR=VALUE, no code
CTF_FORMAT=md
CTF_SORT=path
CTF_TOKEN_BUDGET=120000
CTF_DEFAULT_EXCLUDES=1
CTF_TITLE="Project sources"
```

Activate it three ways:

```bash
ctf -c ~/.ctfrc -e py .            # explicit
CTF_CONFIG=~/.ctfrc ctf -e py .    # environment default
ctf --print-config .               # verify what took effect
```

Parsing rules (`load_config`, `ctf.sh:1084-1123`), in order:

1. A missing file is a usage error: `Config file 'X' does not exist.` (exit `2`). An unreadable file: `Config file 'X' is not readable.` (exit `2`).
2. A **group- or world-writable** file (group/other mode digit in `2,3,6,7`) is ignored entirely: `[WARN] Config 'X' is group/world writable (mode 666) — ignored for safety.` Rationale: such a file could be planted by another local user.
3. Line endings: a trailing CR is stripped (CRLF files work); leading whitespace is ignored.
4. Blank lines and comments (`#` or `;` as the first non-space character) are skipped.
5. An optional `export ` prefix is stripped.
6. The line must match `^([A-Za-z_][A-Za-z0-9_]*)=(.*)$`; otherwise: `[WARN] Config line ignored (not VAR=VALUE): <first 60 chars>`.
7. The key must be on the whitelist; otherwise: `[WARN] Config variable ignored (not in the CTF_* whitelist): <key>`.
8. Surrounding matching quotes (`"…"` or `'…'`) are removed from the value.
9. The value is checked for shell metacharacters (below); on rejection: `[WARN] Config value rejected (shell metacharacters): <key>`.
10. Assignment happens via `printf -v "$key" '%s' "$val"` — never `eval`, never word-splitting.

## The variable whitelist

`CTF_CONFIG_VARS` (`ctf.sh:1080`) — exactly these 31 variables, with their command-line equivalents and defaults:

| Config variable | Option equivalent | Default | Values |
|:---|:---|:---|:---|
| `CTF_SRC_DIR` | positional `SOURCE_DIR` | `.` | existing directory |
| `CTF_OUT_FILE` | `-o`, `--output` | computed name | path or `-` |
| `CTF_FORMAT` | `-F`, `--format` | `md` | `md` `json` `jsonl` `txt` |
| `CTF_HEADING_LEVEL` | `--heading-level` | `3` | 1–6 |
| `CTF_PATH_STYLE` | `--path-style` | `rel` | `rel` `abs` |
| `CTF_SORT` | `--sort` | `path` | `path` `name` `size` `mtime` |
| `CTF_TITLE` | `--title` | `Project Source Code Aggregate` | text |
| `CTF_HEADER` | `--no-header` (inverse) | `1` | `0`/`1` |
| `CTF_SUMMARY` | `--no-summary` (inverse) | `1` | `0`/`1` |
| `CTF_TIMESTAMP` | `--no-timestamp` (inverse) | `1` | `0`/`1` |
| `CTF_TOC` | `--toc` | `0` | `0`/`1` |
| `CTF_METADATA` | `--metadata` | `0` | `0`/`1` |
| `CTF_LINE_NUMBERS` | `--line-numbers` | `0` | `0`/`1` |
| `CTF_LANG_STYLE` | `--lang-style` | `fenced` | `fenced` `indent4` `none` |
| `CTF_STRIP_BOM` | `--strip-bom` | `0` | `0`/`1` |
| `CTF_TRUNCATE_LINES` | `--truncate-lines` | `0` | non-negative integer |
| `CTF_TOKEN_BUDGET` | `--token-budget` | `0` | non-negative integer |
| `CTF_BUDGET_ACTION` | `--budget-action` | `truncate` | `truncate` `drop` |
| `CTF_DEDUP` | `--dedup` | `0` | `0`/`1` |
| `CTF_DEFAULT_EXCLUDES` | `--no-default-excludes` (inverse) | `1` | `0`/`1` |
| `CTF_MAX_DEPTH` | `-d`, `--max-depth` | `0` | non-negative integer |
| `CTF_FOLLOW` | `-L`, `--follow` | `0` | `0`/`1` |
| `CTF_MAX_SIZE` | `--max-size` | *(unset)* | bytes **after `parse_size`** — see note |
| `CTF_MIN_SIZE` | `--min-size` | *(unset)* | bytes |
| `CTF_GIT_MODE` | `--git` | *(unset)* | `tracked` `all` |
| `CTF_BINARY_MODE` | `--binary` | `auto` | `auto` `never` `always` |
| `CTF_STRICT` | `--strict` | `0` | `0`/`1` |
| `CTF_COLOR` | `--color` | `auto` | `auto` `always` `never` |
| `CTF_QUIET` | `-q`, `--quiet` | `0` | `0`/`1` |
| `CTF_VERBOSE` | `-v`, `--verbose` | `0` | `0`/`1` |
| `CTF_UPDATE_CHANNEL` | `--update-channel` | `main` | branch/tag name |
| `CTF_UPDATE_TIMEOUT` | `--update-timeout` | `15` | seconds |

> [!NOTE]
> Config values are **not post-processed** the way option arguments are: the option `--max-size 64K` runs through `parse_size`, while a config line is assigned literally. Write byte counts in the config file (`CTF_MAX_SIZE=65536`). The same applies to comma-lists: there is no config-file equivalent of repeated `-e`/`-E` list options — extensions and patterns are command-line territory. Invalid enum/integer values from the config file are caught by the same `validate` pass and produce the usual exit-`2` messages.

## Security rules for config values

A value is rejected (with a warning, without aborting the run) if it contains **any** of:

```text
$(    `    ;    |    &    >    <    $
```

Verified by probe: a config line `CTF_TITLE=x$(touch /tmp/PWNED)` produced `[WARN] Config value rejected (shell metacharacters): CTF_TITLE` and no canary file. The `$` character is rejected outright, so no expansion of any kind can smuggle through; titles needing spaces are fine (`CTF_TITLE="Project sources"` — quotes are stripped before the check, spaces are not metacharacters).

Combined with the whitelist, the perms check and `printf -v` assignment, the config file cannot execute code, redirect output, or set anything outside the 31 documented knobs. Full threat model: [[Security and Threat Model]].

## Environment variables

Read directly by the script (not via the config file):

| Variable | Default | Effect |
|:---|:---|:---|
| `CTF_CONFIG` | *(unset)* | Default config-file path; `-c/--config` overrides it |
| `NO_COLOR` | *(unset)* | Any value sets the colour default to `never` (an explicit `--color always` still colours) |
| `SOURCE_DATE_EPOCH` | *(unset)* | Unix timestamp used instead of "now" in the document header — reproducible builds (both GNU `date -d @N` and BSD `date -r @N` are tried) |
| `CTF_UPDATE_CHANNEL` | `main` | Default update channel |
| `CTF_UPDATE_TIMEOUT` | `15` | Default per-request timeout, seconds |
| `CTF_UPDATE_BASE_URL` | `https://raw.githubusercontent.com/paulmann/ctf-collect-to-file` | Download root override — internal mirror, air-gapped artifact store, or a test server |
| `CTF_BINARY_SCAN_BYTES` | `8192` | Bytes inspected by the fallback binary scan |
| `CTF_BINARY_CTRL_PCT` | `5` | Control-byte percentage above which a file is binary |

`TMPDIR` is honoured wherever temporary files are created (standard behaviour of `mktemp`).

## Inspecting the effective configuration

`ctf --print-config .` runs argument parsing, config loading **and validation** first, then prints the merged state and exits `0` — it is the authoritative answer to "what will ctf do?" (real output in the research sandbox, trimmed):

```text
script            ctf.sh v4.1.0
path              /home/user/.../ctf.sh
ext               *
source            .
output            <default>
format            md
title             Project Source Code Aggregate
git-mode          <find>
follow-symlinks   0
max-depth         0
max-size          <none>
min-size          <none>
binary-mode       auto
default-excludes  1
include           
exclude           
exclude-dir       
sort              path
toc               0
metadata          0
line-numbers      0
lang-style        fenced
strip-bom         0
truncate-lines    0
token-budget      0
budget-action     truncate
dedup             0
strict            0
timestamp         1
color             auto
update-channel    main
update-base       https://raw.githubusercontent.com/paulmann/ctf-collect-to-file
update-timeout    15
tools             awk=1 file=0 od=1 find=1 git=1 curl=0 wget=0 python3=1 perl=1
                  sha256sum=1 stat_c=1 stat_f=0 stat_printf=1 grep_IZ=1
```

The two `tools` lines are the capability-detection result (`ctf.sh:375-446`) — the first thing to check when behaviour looks odd:

| Flag | Feature it enables |
|:---|:---|
| `file` | `file(1)` MIME verdict consulted first in binary detection |
| `git` | `--git tracked/all` |
| `curl`/`wget`/`python3`/`perl` | self-update transports (fallback order); none → bash `/dev/tcp`, HTTP only |
| `sha256sum` (+`shasum` fallback) | `--dedup`, `--metadata` hashes |
| `stat_c`/`stat_f`/`stat_printf` | GNU vs BSD `stat` vs `wc -c` size/mtime paths |
| `grep_IZ` | batched binary classification fast path |

## Examples

A team-standard config with a per-project override:

```ini
# ~/.ctfrc — company defaults
CTF_FORMAT=md
CTF_SORT=path
CTF_DEFAULT_EXCLUDES=1
CTF_TIMESTAMP=1
CTF_TITLE="Source aggregate"
```

```bash
# daily driver
CTF_CONFIG=~/.ctfrc ctf --git all -o context.md .

# one-off: LLM context with a hard budget, reproducible
CTF_CONFIG=~/.ctfrc ctf --git all -e py,sql \
    --token-budget 120000 --no-timestamp -o context.md .

# audit snapshot with hashes
ctf -c ~/.ctfrc --metadata --dedup --sort path -o audit.md .
```

---

## See also

- [[Options Reference]] — the command-line surface (config variables map 1:1)
- [[Security and Threat Model]] — why the config file is data, not code
- [[Reproducibility and CI]] — `SOURCE_DATE_EPOCH` and `--no-timestamp` in pipelines
- [[Troubleshooting#configuration-problems]] — config warnings and their fixes
- [[Windows Guide]] — the PowerShell port has no config-file support
