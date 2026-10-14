# Features and Use Cases

What `ctf` does, for whom, and — equally important — what it deliberately does not do. Every capability listed here is traced to the source or was reproduced by execution at v4.1.0 (commit `c251daf`); the verification method is noted where it matters.

## Contents

- [The three situations ctf exists for](#the-three-situations-ctf-exists-for)
- [Feature matrix](#feature-matrix)
  - [Collection & filtering](#collection--filtering)
  - [Output](#output)
  - [Budgeting & dedup](#budgeting--dedup)
  - [Operations](#operations)
  - [Engineering](#engineering)
- [What ctf is not](#what-ctf-is-not)
- [Honest limitations](#honest-limitations)
- [See also](#see-also)

---

## The three situations ctf exists for

From README §1, each with the commands that realise it:

**1. LLM context.** A model reasons better over one structured document than over twenty pasted fragments: the directory layout, file boundaries and per-file languages survive. `ctf` produces exactly that and can cap it at a token budget you specify.

```bash
ctf --git all --token-budget 120000 -o context.md .
```

**2. Cross-file review.** A branch touching 20 files is easier to read as a single language-tagged document than as 20 diffs. (The document carries language *tags* on fences; the highlighting itself is your Markdown viewer's job.)

```bash
git diff --name-only main...HEAD > /tmp/changed.txt
ctf --files-from /tmp/changed.txt --toc --line-numbers -o review.md .
```

**3. Snapshots and audits.** A reproducible, timestamped aggregate of the sources, with per-file SHA-256 prefixes on request — committable and diffable because `--no-timestamp`/`SOURCE_DATE_EPOCH` make output byte-identical for identical input (probe-verified).

```bash
SOURCE_DATE_EPOCH=$(git log -1 --format=%ct) ctf --git all --metadata -o snapshot.md .
```

## Feature matrix

Everything in one table. "Verified" = reproduced by this wiki's probe battery (147 checks) or covered by the project's own test suite (named).

### Collection & filtering

| Feature | Options | Verified |
|:---|:---|:---|
| Extension filters (comma lists, repeatable, case-insensitive, dot optional) | `-e`, `--ext` | probe + `test_cli` |
| Exclude/include globs (`*` crosses `/`; basename also matched) | `-E`, `-I` | probe + `test_collect` |
| Directory-name exclusion at any depth | `--exclude-dir` | probe |
| 49 built-in excluded dirs + 22 file globs (VCS, deps, build, caches, IDE) — pruned **before descent** | default excludes; `--no-default-excludes`, `--list-default-excludes` | probe |
| Source root never excluded, even when named `dist`/`build`/`out` | `-mindepth 1` | probe + `test_collect` |
| Depth and size limits (`K/M/G/T` suffixes) | `-d`, `--max-size`, `--min-size` | probe |
| Git enumeration: index, or index+untracked honouring `.gitignore` | `--git tracked\|all` | probe |
| Explicit file lists, newline- or NUL-separated, stdin supported | `--files-from` | probe |
| Symlink policy: invisible in find mode, reported in list modes, followed on request | `-L` | probe (see [[Filtering and Selection#symlinks-three-behaviours]]) |
| Deterministic binary detection: NUL or >5 % control bytes in the first 8 KiB; high bytes are text; `file(1)` consulted when present | `--binary auto\|never\|always` | probe (8-run determinism) + `test_binary` |
| Every skip counted **by reason**; invariant `candidates = collected + skipped` | summary table, `--stats`, `-v` | probe + `test_output` |

### Output

| Feature | Options | Verified |
|:---|:---|:---|
| Four formats: Markdown, JSON (one object), JSONL (streamable), plain text | `-F md\|json\|jsonl\|txt` | probe (JSON parsed, round-trips exact) |
| Per-file fences computed so content can never escape (CommonMark closing rule; shorter of backticks/tildes wins) | automatic | probe + `test_output` |
| ~90-extension language-tag map + special file names (`Dockerfile`, `Makefile`, `Jenkinsfile`, …) | automatic | probe spot checks |
| GitHub-compatible table of contents | `--toc` | probe |
| Per-file metadata comment: bytes · lines · size · `sha256/12` | `--metadata` | probe (hash cross-checked against `sha256sum`) |
| Line numbers (`%6d\| `), BOM stripping, per-file line cap | `--line-numbers`, `--strip-bom`, `--truncate-lines` | probe |
| Heading depth, relative/absolute paths, custom title, header/summary toggles | `--heading-level`, `--path-style`, `--title`, `--no-header`, `--no-summary` | probe |
| Indented-code or raw styles instead of fences | `--lang-style fenced\|indent4\|none` | probe |
| Byte-identical output for identical input | `--no-timestamp`, `SOURCE_DATE_EPOCH` | probe |
| Clean stdout piping (`-o -`; all diagnostics on stderr) | `-o -` | probe |
| Dry-run TSV and `key=value` statistics | `-n`, `--stats` | probe |
| Atomic writes, symlink write-through, umask permissions, temp cleanup, output never collected into itself | automatic | probe + `test_safety` |
| Byte-identical documents from the Windows port | parity suite | `test_parity` (CI; needs `pwsh`) |

### Budgeting & dedup

| Feature | Options | Verified |
|:---|:---|:---|
| Estimated token budget, `ceil(bytes/4)`, spent in `--sort` order | `--token-budget` | probe (arithmetic reproduced) |
| Truncate at line boundaries (marked, counted) or drop (counted) | `--budget-action truncate\|drop` | probe |
| Byte-identical files emitted once | `--dedup` | probe |
| Sort orders: path, name, size↓, mtime↓ — deterministic tie-breaks | `--sort` | probe |

### Operations

| Feature | Options | Verified |
|:---|:---|:---|
| Config file as **data**: 31-var whitelist, metacharacter rejection, world-writable refusal, no `eval` | `-c`, `CTF_CONFIG` | probe + `test_safety` |
| Effective-config + capability report | `--print-config` | probe |
| Self-update with 4 validation gates, timestamped backup, inode-preserving write, sibling refresh | `--check-update`, `--update`, `--update-channel`, `--update-force`, `--update-timeout` | probe (against local HTTP server, incl. all refusal paths) + `test_update` |
| Transport fallback chain curl → wget → python3 → perl → bash `/dev/tcp` (explicit no-TLS message) | automatic | probe (python3 path) |
| Mirror/air-gap override | `CTF_UPDATE_BASE_URL` | probe |
| CI-gate exit codes: `0/1/2/3/4`, `--check-update` = 3 on newer-or-unreachable | automatic | probe |
| Exit-code contract + `--strict` | `--strict` | probe |
| Colour control, stderr-only | `--color`, `NO_COLOR` | probe |
| Quiet/verbose diagnostics incl. per-skip reasons | `-q`, `-v` | probe |

### Engineering

| Feature | Evidence |
|:---|:---|
| Single file per platform, zero runtime dependencies, no build step | DR-01; `ctf.sh` 2 222 lines, `ctf.ps1` 1 139 lines |
| bash 4.2 floor enforced statically (no 4.3+ constructs) | `test_meta` source guard |
| 8-file test suite, no framework, no network, no root | `tests/`; README documents 243 assertions (executed count is environment-dependent — see [[Troubleshooting]]) |
| CI: shellcheck (style), `bash -n`, tests on Ubuntu+macOS, version consistency, PowerShell parse + parity, line-ending policy | `.github/workflows/ci.yml` |
| Documented defect history and decision log | `docs/ANALYSIS.md` (D1–D20), `docs/DECISIONS.md` (DR-01–DR-20) |
| External adversarial verification published in-repo | `docs/field-report-2026-10-14/` — 13/13 fixtures round-trip byte-exact on v4.0.0 |

## What ctf is not

- **Not an archiver.** No compression, no zip/tar, no random access. The output is one plain-text document; extraction is a viewer/parser concern (the field report ships a third-party round-trip verifier as an example).
- **Not a highlighter.** Language tags annotate fences; rendering is the viewer's job.
- **Not a token-exact tool.** The budget uses a documented estimate, not a tokenizer (DR-20).
- **Not a secret scanner.** Whatever is in the tree goes into the document; filtering is by path/extension/size, not by content sensitivity. Review untrusted trees with `--dry-run` first.
- **Not a daemon/service/API.** One process, one document, exit.

## Honest limitations

The author's own residual-limits list (`docs/ANALYSIS.md`), confirmed against the code:

1. A file under ~1 KiB of high-entropy data with no NUL and very few control bytes can pass binary detection (probability ≈ 10⁻⁵ for 100 random bytes). Levers: `--ext`, `--binary always`, `--max-size`.
2. UTF-16 sources classify as binary (they contain NUL) and are skipped; no transcoding — use `iconv` first.
3. `--config` and `--print-config` are not ported to PowerShell; `--files-from -` (stdin) exits `2` there.
4. Windows option-name deltas forced by case-insensitive parameter binding: `-V` = verbose, `-E` = ext, `--verbose` is a silent no-op (use `-v`/`-Trace`). Details: [[Windows Guide]].
5. Sort order for non-ASCII: bash sorts bytes (`LC_ALL=C`), .NET sorts UTF-16 code units ordinally — identical within the BMP, divergent only for characters outside it.
6. Equal-size file order is deterministic (path tiebreak) but is not creation order; use `--sort mtime` for recency.
7. Self-update is content-validated, not signature-verified ([[Security and Threat Model]]).

Known open defects in v4.1.0 (external field report, reproducing on a clean clone): missing executable bit on `ctf.sh`/`install.sh`, and three style-level shellcheck SC2015 findings in the `--update` write path. Neither affects the produced document; workarounds in [[Troubleshooting]].

---

## See also

- [[Getting Started]] — five minutes to a first document
- [[Usage Guide]] — the recipes sketched above, in full
- [[Options Reference]] — the complete option surface
- [[Design Philosophy]] — why each limitation is a decision, not an oversight
- [[Security and Threat Model]] — limitations 1, 2 and 7 in threat context
