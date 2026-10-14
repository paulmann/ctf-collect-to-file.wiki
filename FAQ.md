# FAQ

Short answers to short questions. Each answer links to the page with the full story.

## Contents

- [General](#general)
- [Behaviour](#behaviour)
- [Platforms](#platforms)
- [Updates and security](#updates-and-security)
- [See also](#see-also)

---

## General

**What does "ctf" stand for?**
Collect To File. It has nothing to do with Capture-The-Flag competitions — the name collision is coincidental, and the tool contains no security-exploitation functionality. ([[Home]])

**What exactly does it produce?**
One plain-text document — Markdown by default, or JSON, JSONL or text — containing the selected files under per-file headings, with relative paths preserved, a provenance header and a summary with skip reasons. Not an archive: no compression, no zip/tar semantics. ([[Output Formats]])

**Does it execute any of the code it collects?**
No. Content flows from source files to the document through `cat`/`tail`/`sed`/`awk` appends; the bash code contains no `eval`, file names are never interpreted, and the test suite asserts that a file named `cmd$(touch PWNED).py` creates nothing. ([[Security and Threat Model]])

**What are the dependencies?**
None to install: one bash script (Linux/macOS) or one PowerShell script (Windows). At runtime it needs a standard POSIX userland (`awk` is the only hard requirement; `find` too, unless you enumerate with `--git`/`--files-from`). `git`, `file`, `sha256sum`/`shasum` and `curl`/`wget`/`python3`/`perl` are optional and auto-detected — `ctf --print-config .` shows what was found. ([[Installation and Deployment#requirements]])

**Which license?**
MIT. Author: Mikhail Deynekin. ([[Home]])

**How do I cite the exact producer of a document?**
Every Markdown/txt header embeds a `Tool` row (`ctf.sh v4.1.0`) and JSON embeds `tool`/`version` fields; `ctf --version` prints the same string. ([[Changelog and Versioning]])

## Behaviour

**Why is a file missing from my document?**
Read the **Skip reasons** table at the end of the document, or run `ctf --stats .` / add `-v` for per-file `[DEBUG] skip (<reason>)` lines. The 17 reasons are defined in one table. ([[Troubleshooting#skip-reason-dictionary]])

**Why is my code block fenced with `~~~` instead of backticks?**
Because your file contains a backtick-fence line. ctf computes, per file, the shortest fence that content cannot close: with a 3-backtick run inside, backticks would need 4 characters but tildes need only 3 — tildes win. This is correctness, not style. ([[Output Formats]], DR-09 in [[Design Philosophy]])

**Are the token counts accurate?**
No, and they say so everywhere: `est_tokens` = `ceil(bytes / 4)` per file. Conservative for source code (budgets under-fill rather than overflow); under-counts CJK. No real tokenizer is used — that would add a dependency. ([[Token Budgets and LLM Context]])

**Why did `ctf /nonexistent` say "Invalid extension"?**
A positional argument that is not an existing directory goes to the EXTENSION slot first; a slash in an extension is a usage error. To get the missing-directory message, pass the source explicitly after options: `ctf -e php /nonexistent`. ([[Options Reference#positional-arguments-and-slot-filling]])

**Will it collect a `node_modules` or `.git` tree?**
Not by default: 49 directory names and 22 file globs are excluded (and pruned *before descent*, so they cost nothing). `--list-default-excludes` prints both lists; `--no-default-excludes` turns them off. The source root itself is never excluded — `ctf js ./dist` works. ([[Filtering and Selection]])

**Does it follow symlinks?**
Not by default. In filesystem mode symlinks are not even enumerated; in `--git`/`--files-from` modes they are reported as `skip_symlink`. `-L` follows them. ([[Filtering and Selection#symlinks-three-behaviours]])

**Can the same run twice produce different bytes?**
Only the timestamp differs. Add `--no-timestamp` (or set `SOURCE_DATE_EPOCH`) and the output is byte-identical for identical input — verified. Binary detection, sorting and counters are deterministic by construction (that determinism was the headline fix of 4.0.0). ([[Reproducibility and CI]])

**Can I collect binary files?**
They are skipped by default (reason `binary`: NUL byte or >5 % control bytes in the first 8 KiB). `--binary never` forces inclusion — the document will contain raw bytes, which is rarely what you want in Markdown. UTF-16 text counts as binary (NUL bytes); transcode with `iconv` first. ([[Filtering and Selection]], [[Features and Use Cases#honest-limitations]])

**What happens if the output file already exists?**
It is overwritten, with `[WARN] Output file 'X' exists — overwriting.` The write is atomic (temp files + `mv` in the same directory); a symlinked destination is written through, preserving the link. A previous document inside the scanned tree is never collected into the new one (skip reason `output-file`). ([[Security and Threat Model#output-path-safety]])

## Platforms

**Does it run on macOS?**
Yes, with bash 4.2+ — the system's `/bin/bash` is 3.2 and is refused with a clear message; install a newer bash and put it first on PATH. BSD userland (`stat -f`, BSD `date`) is auto-detected. ([[Installation and Deployment]])

**Can I run `ctf.sh` with zsh/dash/sh?**
No. The interpreter guard refuses non-bash shells (exit `1`, message says so). The script uses bash arrays, `[[ … ]]` pattern matching and `printf -v`. ([[Troubleshooting#interpreter-and-environment-problems]])

**Why does `ctf --version` on Windows sometimes create a file called `all---version-files.md`?**
You invoked the raw `ctf.ps1` via a bare name on PATH: PowerShell does not bind `--long-option` arguments to script parameters, so `--version` became the positional `Extension` and a collection ran. Use the installed launcher (`install-ctf.ps1` puts only `bin\ctf.cmd` on PATH) or call `ctf.bat`/`pwsh -File ctf.ps1`. ([[Windows Guide#trap-1-powershell-does-not-bind---long-options]])

**Why does `--verbose` print nothing on Windows?**
It binds to PowerShell's *common* `-Verbose` parameter, not the script's trace flag — a silent no-op (measured: 0 debug lines vs 1 for `-v`). Use `-v` or `-Trace`. ([[Windows Guide#the---verbose-no-op]])

**Is the Windows output identical to Linux?**
Byte-identical for the 21 option combinations asserted by `tests/test_parity.sh` (which runs in CI when `pwsh` is present): the port writes UTF-8 without BOM, explicit LF, ordinal sorting, byte-exact content copies. Option *names* differ in a few platform-forced cases (`-V`, `-E`, `--verbose`, no `--config`). ([[Windows Guide]], [[Architecture#the-powershell-port]])

## Updates and security

**Does ctf phone home?**
Only when you ask: `--check-update`/`--update` contact `raw.githubusercontent.com` (and `api.github.com` for the `latest` channel). Nothing else in any code path makes network requests. ([[Self-Update Guide]])

**Are updates signed?**
No. They are *content-validated* before install — minimum size, shebang, `bash -n`, embedded-version cross-check — with a timestamped backup and inode-preserving write, but there is no cryptographic signature. For controlled environments use `CTF_UPDATE_BASE_URL` with an internal mirror plus out-of-band checksums, or install from pinned tags and skip `--update`. ([[Self-Update Guide#security-properties-and-limits]], [[Security and Threat Model]])

**Can a malicious config file hurt me?**
The config format is data-only: a 31-variable `CTF_*` whitelist, rejection of values containing `$(`, backtick, `;`, `|`, `&`, `<`, `>` or `$`, no `eval`, and group/world-writable files are ignored outright. One measured surprise: for variables the file *does* set, the config **overrides command-line options** (load order). ([[Configuration Reference#precedence]])

**Can a malicious file name or file content hurt the document consumer?**
ctf's side is defended (no execution, fence escape-proofing, display sanitisation, JSON control-character stripping). But the document is a rendering of untrusted input: if you collect an untrusted tree and hand the Markdown to a viewer that renders raw HTML, the *viewer's* rules apply. Inspect untrusted trees with `--dry-run` first. ([[Security and Threat Model]])

**Why does `./ctf.sh` say Permission denied on a fresh clone?**
v4.1.0 commits `ctf.sh`/`install.sh` without the executable bit (a known open finding of the project's own field report; its test suite fails on exactly this). Run `bash ctf.sh`, `chmod +x`, or `make install`. ([[Troubleshooting#permission-denied-on-a-fresh-clone]])

**How big a tree can it handle?**
Cost is linear: metadata in batches of ≤200 files, one `cat` per collected file. Published reference points: 2 000 small files in 9.0 s; 600 files / 13 MiB in 2.7 s (author's 2-CPU container); this wiki's sandbox measured 600 files / ~7 MiB in ~3 s. ([[Performance and Batching]])

---

## See also

- [[Troubleshooting]] — when the short answer is not enough
- [[Options Reference]] — the full option surface
- [[Design Philosophy]] — the reasoning behind the answers above
- [[Home]] — wiki index
