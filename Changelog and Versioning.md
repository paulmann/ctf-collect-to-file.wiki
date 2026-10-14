# Changelog and Versioning

How `ctf` versions itself, what each release changed, and what upgrading between major versions means for your scripts. The project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) and [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); `CHANGELOG.md` in the repository is the normative record — this page summarises and cross-references it.

## Contents

- [Versioning mechanics](#versioning-mechanics)
- [Release history](#release-history)
- [4.1.0 — Windows installation, agent docs, field report](#410--windows-installation-agent-docs-field-report)
- [4.0.0 — the correctness rewrite](#400--the-correctness-rewrite)
- [Earlier releases](#earlier-releases)
- [Migrating from v1–v3](#migrating-from-v1v3)
- [Versions and the update channels](#versions-and-the-update-channels)
- [See also](#see-also)

---

## Versioning mechanics

- **One source of truth**: the `VERSION` file. `tests/test_meta.sh` fails the build if it disagrees with the `CTF_SCRIPT_VERSION` constant in `ctf.sh` (and the `$ScriptVersion` in `ctf.ps1`, and the `ctf.bat` header). A CI job additionally requires a matching `CHANGELOG.md` entry and README badge. This ended the v3-era drift where three files claimed three versions (defect D8).
- **Tags**: at the time of this wiki's research (commit `c251daf`), the repository carries a single git tag, `v4.1.0`, while `CHANGELOG.md` links release pages for both `v4.0.0` and `v4.1.0`. `--update-channel latest` resolves through the GitHub releases API, so it tracks whatever GitHub reports as the newest release, independent of local tags.
- **Semver in practice**: 4.0.0 changed output bytes and exit codes (major); 4.1.0 added documentation and installers while the engine stayed byte-identical to 4.0.0 apart from version constants (minor).

## Release history

| Version | Date | Theme |
|:---|:---|:---|
| 1.0.0 | 2025-04 | Initial release: `ctf.sh`, bash-only, Linux |
| 2.0.0 | 2025-06 | Binary-detection fallback, improved path resolution |
| 3.0.0 | 2025-08 | Atomic writes, dynamic Markdown fences, symlink-aware finalisation |
| 3.1.0 | 2025-10 | Windows support via a BAT + embedded-PowerShell hybrid; encoding detection |
| 4.0.0 | 2026-10-08 | The correctness rewrite: deterministic collection, self-update, test suite, Windows port, 2×+ performance |
| 4.1.0 | 2026-10-14 | Windows installer + agent guide (`SKILL.md`), external field report published, version bump (engine unchanged) |

## 4.1.0 — Windows installation, agent docs, field report

The engine is **byte-identical to 4.0.0** except version constants — 4.1.0 is a packaging and documentation release.

**Added:**

- `install-ctf.ps1` — Windows installer that copies the engine byte-for-byte, writes a `bin\ctf.cmd` launcher with delayed expansion disabled, and adds only that `bin` directory to the **user** PATH. It exists because the obvious layouts fail silently (both reproduced on PowerShell 7.6): a bare `ctf` resolving to `ctf.ps1` does not bind `--long-options` (`ctf --version` ran a *collection*, writing `all---version-files.md`), and `cmd.exe` picking `ctf.bat` under `EnableDelayedExpansion` deletes `!` from arguments (a path `B:\!1\src` silently became `B:`). Full story: [[Windows Guide]].
- `SKILL.md` — an agent-facing guide (installation, usage, option-name deltas, exit codes, troubleshooting table).
- README §10.1–§10.4 — installed layout, the two traps, the measured bash↔PowerShell option-parity table, line-ending/lint constraints.
- `docs/field-report-2026-10-14/` — an external field report published **as received**, with its reproduction tooling and raw evidence: a v3 packaging incident post-mortem, independent re-verification of v4.0.0 against a 13-file adversarial battery (13/13 round-trip byte-exact), and requirements R1–R9 for future work. Two findings reproduce on a clean clone and remain **open** in 4.1.0: the missing executable bit on `ctf.sh`/`install.sh`, and shellcheck SC2015 ×3 in the `--update` write path.
- `docs/field-report-2026-10-14/.gitattributes` — disables line-ending normalisation under `evidence/` (those bytes — CRLF, NUL — *are* the evidence; `MANIFEST.sha256` must verify against committed content).

**Changed:** version constants bumped in `VERSION`, `ctf.sh`, `ctf.ps1`, `ctf.bat`, README badge, `SKILL.md` — the only edits to engine files.

## 4.0.0 — the correctness rewrite

The release that turned `ctf` from a handy script into a tested tool. Every fixed defect below is reproduced by a test in `tests/` (defect details and repro commands: `docs/ANALYSIS.md`).

**Fixed — correctness (these changed output bytes):**

- **Non-deterministic binary detection** (critical). v3's `head | od | tr | grep -q` pipeline raced with `pipefail`: `grep -q` exits early, `od` dies of SIGPIPE, the file classifies as *text* — six identical runs collected 3, 2, 4, 4, 3, 4 files and the document contained NUL bytes. Now a single `od | awk` pass with no early-exiting consumer; 8-run byte-identity asserted.
- **Binary detection no longer depends on `file(1)`** and no longer treats high bytes as binary evidence — UTF-8, CP1251, KOI8-R and emoji sources are not dropped anymore.
- **A source root named like an excluded directory was skipped entirely** (`ctf js ./dist` collected 0 files and reported success). Fixed with `-mindepth 1` plus a fallback for `find` builds without it.
- **A file name containing a newline broke the Markdown structure**; display strings are now flattened (`sanitize_display`), content stays verbatim.
- **A file name containing a TAB corrupted the sort table** and silently dropped the file, violating `candidates = collected + skipped`; sort keys are sanitised and the invariant is asserted at runtime with a discovery-order fallback.
- **Exit codes**: v3 returned `1` for everything; v4 distinguishes `0/1/2/3/4`.
- **Output permissions**: the document inherited `mktemp`'s `0600`; now `0666 & ~umask` (normally `0644`).
- **Version drift** (3.0.0 vs 3.1.0 across files): single `VERSION` file, test-enforced.

**Added — self-update:** `--check-update` (machine-readable one-liner; exit `3` = newer-or-unreachable, CI-gate ready), `--update` (validated download, timestamped backup, inode-preserving write, sibling refresh), `--update-channel main|latest|<ref>`, `--update-force`, `--update-timeout`, `CTF_UPDATE_BASE_URL` mirror override, transport chain curl → wget → python3 → perl → bash `/dev/tcp` (explicit no-TLS message). Details: [[Self-Update Guide]].

**Added — collection:** `--git tracked|all`, `--files-from` (stdin, NUL-separated), comma-list `-e`, `-E`/`-I` globs, `--exclude-dir`, default excludes (+`--no-default-excludes`, `--list-default-excludes`), `-d`, `--max-size`/`--min-size` with K/M/G/T, `-L`, `--binary auto|never|always`.

**Added — output:** `-F md|json|jsonl|txt`, `--token-budget` + `--budget-action`, `--toc`, `--metadata` (bytes/lines/sha256-12), `--line-numbers`, `--truncate-lines`, `--strip-bom`, `--lang-style`, `--heading-level`, `--path-style`, `--sort path|name|size|mtime`, `--title`, `--no-header/-summary/-timestamp`, `--dedup`, skip-reason reporting, `-o -` clean stdout, `--dry-run` TSV, `--stats`.

**Added — engineering:** the 8-file test suite (no framework, no network, no root), `--print-config`, config file as data (`-c`, whitelist, metacharacter rejection, world-writable refusal), source guard (script is sourceable for white-box tests), shellcheck-clean at style severity, bash-4.2 source guard, `VERSION`/`CHANGELOG`/`.gitattributes`/`.editorconfig`/`Makefile`/`install.sh`/GitHub Actions CI, and `docs/ANALYSIS.md`.

**Changed — performance:** batched metadata reads (sizes via `stat --printf`, binary classification via `grep -IlZ`, line/fence/byte scans via one `awk` pass per ≤200 files); hot-path helpers return through globals instead of command substitution. Measured: 2 000 small files 19.0 s → 9.0 s; 600 files / 13 MiB in 2.7 s (author's container, 2 CPU). Output byte-identical to the unbatched implementation. Details: [[Performance and Batching]].

**Removed:** the BAT+PowerShell polyglot that extracted its payload with `more +N` — replaced by the thin `ctf.bat` launcher and first-class `ctf.ps1`.

## Earlier releases

Pre-4.x entries are terse in `CHANGELOG.md` (the project's own history-keeping started in earnest with 4.0.0):

- **3.1.0 (2025-10)** — Windows support via BAT + embedded PowerShell hybrid; encoding detection.
- **3.0.0 (2025-08)** — atomic writes, dynamic Markdown fences, symlink-aware finalisation. (The field report's incident concerned a v3.0.0-era build: its document survived byte-complete but suffered silent CRLF conversion of content and lacked hashes — both addressed by the v4 rewrite.)
- **2.0.0 (2025-06)** — binary-detection fallback, improved path resolution.
- **1.0.0 (2025-04)** — initial release: `ctf.sh`, bash-only, Linux.

## Migrating from v1–v3

The positional form `ctf [EXTENSION] [SOURCE_DIR] [OUTPUT_FILE]` still works. One **deliberate refinement**: when `-e/--ext` or `-o/--output` already filled a slot, remaining positionals fill only the *unset* slots, and an argument naming an existing directory is always the source. So `ctf -e php ./src` means "extension php, source ./src" — v3-era scripts that relied on `./src` becoming a second extension (and silently scanning `.`) now do the intended thing. Exit codes changed meaning (v3: `1` for everything; v4: `0/1/2/3/4`) — scripts checking `$?` may need updating. Document bytes differ from v3 for trees containing binaries, non-ASCII sources, or roots named like excluded directories — all *fixes*, not regressions (D1–D6 above).

## Versions and the update channels

| Channel | Tracks | Use when |
|:---|:---|:---|
| `main` (default) | head of the `main` branch | you want the current development state |
| `latest` | newest GitHub **release** (via `api.github.com`) | you want published releases only |
| `<ref>` | an exact branch or tag, e.g. `v4.1.0` | you pin |

`ctf --version` prints the installed version; the document header's `Tool` row embeds it in every aggregate (`ctf.sh v4.1.0`), so any produced document self-identifies its producer. `--check-update` compares dotted-numeric versions per component (`4.10.0 > 4.9.0`), with no `sort -V` dependency.

---

## See also

- [[Self-Update Guide]] — installing newer versions safely
- [[Installation and Deployment]] — pinned-tag deployment
- [[Design Philosophy]] — the defect audit (D1–D20) behind 4.0.0
- [[Troubleshooting]] — the open 4.1.0 defects and their workarounds
- [[Reproducibility and CI]] — the version-consistency CI job in context
