# Glossary

Canonical vocabulary of this wiki and of `ctf` itself. One concept, one term — the "avoid" column names the synonyms this documentation deliberately does not use, because five names for one thing is how documentation rots. Terms coined by the project's source code (skip reasons, counter names, option names) are authoritative as written.

## Contents

- [Core concepts](#core-concepts)
- [Pipeline stages](#pipeline-stages)
- [Output and rendering](#output-and-rendering)
- [Filtering](#filtering)
- [Updates and operations](#updates-and-operations)
- [Platforms and artifacts](#platforms-and-artifacts)
- [See also](#see-also)

---

## Core concepts

| Term | Definition | Avoid saying |
|:---|:---|:---|
| **ctf** | The tool; always lowercase, in code font. Stands for *Collect To File*; unrelated to Capture-The-Flag. | `CTF` uppercase (reserved for `CTF_*` variables), "the app" |
| **collect** | Copy the content of selected files into the aggregate document. | "pack", "archive", "compress" |
| **aggregate document** (or **document**) | The single output file `ctf` produces (Markdown, JSON, JSONL or text). A plain-text document — not an archive. | "bundle" (except in example file names), "archive", "report" |
| **engine** | The implementation script itself: `ctf.sh` (bash) or `ctf.ps1` (PowerShell). | "core", "binary" |
| **source root** | The directory `ctf` walks (`SOURCE_DIR` positional or default `.`), resolved to an absolute path. Never itself excluded, whatever its name. | "base directory", "project dir" |

## Pipeline stages

| Term | Definition | Avoid saying |
|:---|:---|:---|
| **candidate** | A file enumerated by discovery, before filtering. Counter: `candidates`. | "found file" |
| **collected** | A file whose content entered the document. Counter: `collected`. Invariant: `candidates = collected + skipped`. | — |
| **skipped** | A candidate rejected by some filter, always with a recorded **skip reason**. Counter: `skipped`. | "dropped" (reserved for `--budget-action drop`), "filtered out", "lost" |
| **discovery** | The enumeration phase: filesystem walk (`find`), git enumeration (`--git`), or explicit lists (`--files-from`). | "scan" (reserved for the per-file awk metadata pass) |
| **selection** | The filtering phase (`select_files` + `keep_file` + size limits) that turns candidates into the selected set. | — |
| **scan record** | The per-file numbers one `awk` pass computes: `lines mb mt bsum ctrl` (line count, longest backtick/tilde fence runs, byte sum, control-byte count). | — |
| **batch** | A chunk of ≤200 files (or ≤90 000 argv bytes) processed by one child process for sizes, binary classification or scanning. | — |

## Output and rendering

| Term | Definition | Avoid saying |
|:---|:---|:---|
| **fence** | The Markdown code-fence string emitted around a file's content, computed per file: one character longer than the longest closing-style fence run inside it (minimum 3), backticks or tildes — whichever is shorter. Guarantees content cannot close its own block. | "delimiter", "code block marker" |
| **language tag** | The identifier after the opening fence (`php`, `python`, `dockerfile`, …), chosen by the file-name/extension map. ctf supplies tags; **highlighting is the viewer's job**. | "syntax highlighting" (ctf has none) |
| **estimated tokens** | `ceil(bytes / 4)` per file, summed — the budget unit. Always labelled estimated; conservative for source, under-counting for CJK. | "tokens" bare, "token count" |
| **token budget** | The `--token-budget N` cap on the document's estimated tokens, spent in `--sort` order. | "context limit" |
| **skip-reasons table** | The `Reason | Count` table closing the Markdown document whenever anything was skipped; the first place to look when a file is missing. | — |
| **display sanitisation** | Replacement of LF/CR with `␤` and TAB with a space in *display strings only* (headings, TOC, TSV) so hostile file names cannot break structure. File content is never sanitised. | — |
| **reproducible output** | Byte-identical documents for identical input, via `--no-timestamp` or `SOURCE_DATE_EPOCH`. | "deterministic output" ("determinism" is reserved for the binary-detection fix) |
| **write-through** | Writing into an existing symlink destination (`cat > target`) so the link survives, instead of `mv` replacing it with a regular file. | "overwrite" (ambiguous) |
| **atomic write** | Assembling the document in temp files in the output directory and `mv`-ing it into place on the same filesystem; a failed run cannot truncate an existing document. | — |

## Filtering

| Term | Definition | Avoid saying |
|:---|:---|:---|
| **default excludes** | The built-in lists: 49 directory names (VCS, dependencies, build output, caches, IDE) and 22 file globs (minified, maps, lock files, compiled artefacts). Pruned before descent in filesystem mode; disabled wholesale by `--no-default-excludes`. | "blacklist" |
| **skip reason** | The per-rejection label counted in `CTF_SKIP_COUNT`, shown in the summary table (`too-large`), in `--stats` sanitised (`skip_too_large`), and in `-v` per file. 17 values; dictionary in [[Troubleshooting#skip-reason-dictionary]]. | — |
| **binary detection** | Classification of a file as binary by NUL byte in the first 8 KiB or >5 % C0 control bytes (`file(1)` verdict first when installed). High bytes are *not* evidence — non-ASCII text stays text. | "content sniffing" |
| **positional slots** | The `EXTENSION`/`SOURCE_DIR`/`OUTPUT_FILE` filling rules for v1–v3-style arguments: options fill slots first; an existing-directory argument always takes the source slot. | "legacy args" (except when discussing v1–v3 history) |

## Updates and operations

| Term | Definition | Avoid saying |
|:---|:---|:---|
| **self-update** | The explicit `--check-update` / `--update` flow. Nothing is automatic. | "auto-update" |
| **update channel** | What `--update` tracks: `main` (branch head, the default), `latest` (newest GitHub release), or any branch/tag ref. | "branch" (a channel can be a tag) |
| **transport** | The HTTP fetch tool in the fallback chain curl → wget → python3 → perl → bash `/dev/tcp` (the last one HTTP-only, and it says so). | "downloader" |
| **validation gates** | The four pre-install checks on a downloaded script: size ≥ 4096 B, leading shebang, clean `bash -n`, embedded-version cross-check. Content validation — **not** signature verification. | "signature check" |
| **CI gate** | Using `ctf --check-update`'s exit code (`0` current; `3` newer-or-unreachable) or `--stats`/`--strict` in pipelines. | — |
| **config file** | The `VAR=VALUE` defaults file (`-c`/`CTF_CONFIG`): data, never code — 31-name `CTF_*` whitelist, metacharacter rejection, world-writable refusal. Measured precedence quirk: it overrides CLI options. | "settings", "rc" (except `~/.ctfrc` as an example name) |

## Platforms and artifacts

| Term | Definition | Avoid saying |
|:---|:---|:---|
| **bash implementation** | `ctf.sh` — the reference implementation, bash 4.2+, Linux/macOS. | "Linux version" (it runs on macOS too) |
| **PowerShell port** | `ctf.ps1` — the Windows implementation, PowerShell 5.1+, byte-parity enforced against the bash output. | "Windows version" (pwsh runs elsewhere; the port targets Windows) |
| **launcher** | `ctf.bat` (upstream, 68 lines) or the installer-written `bin\ctf.cmd` (delayed expansion disabled) — thin scripts that find and invoke the engine, forwarding arguments and exit codes. | "wrapper" |
| **parity** | Byte-identical documents and equivalent CLI behaviour across the two implementations; asserted by `tests/test_parity.sh` (21 option combinations, 43 long options) in CI. | "compatibility" (weaker) |
| **installer** | `install.sh` / `make install` (POSIX) or `install-ctf.ps1` (Windows: engine to `lib\`, launcher to `bin\`, `bin\` on the user PATH). | — |
| **field report** | `docs/field-report-2026-10-14/` — an external adversarial verification of v4.0.0 published in-repo as received, with evidence logs and requirements R1–R9. | — |
| **DR / D** | Numbered design decisions (DR-01…DR-20, `docs/DECISIONS.md`) and audited v3 defects (D1…D20, `docs/ANALYSIS.md`) — the project's public rationale and defect history. | — |

---

## See also

- [[Home]] — wiki index
- [[Options Reference]] — terms in their option-by-option context
- [[Architecture]] — where each concept lives in the code
- [[Design Philosophy]] — why the vocabulary is the way it is
