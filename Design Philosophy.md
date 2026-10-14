# Design Philosophy

`ctf` keeps its rationale in the open: `docs/DECISIONS.md` records twenty design decisions (DR-01…DR-20), each as *context → decision → justification → what it cost → how it is controlled*, and `docs/ANALYSIS.md` records the twenty v3 defects (D1…D20) that motivated the v4 rewrite, each with reproduction commands. This page distils both into English reference form. Where a decision is enforced mechanically (a test, a CI job, a runtime assertion), the control is named — decisions without controls are how D1–D20 happened in the first place.

## Contents

- [The rewrite: from v3's 20 defects to v4](#the-rewrite-from-v3s-20-defects-to-v4)
- [The twenty decisions](#the-twenty-decisions)
- [Patterns behind the decisions](#patterns-behind-the-decisions)
- [See also](#see-also)

---

## The rewrite: from v3's 20 defects to v4

`docs/ANALYSIS.md` audited v3.1.0 and found twenty defects. The three critical ones define v4's character:

| # | Defect (v3) | Root cause | v4 fix + control |
|:---|:---|:---|:---|
| D1 | **Non-deterministic binary detection** — six identical runs collected 3, 2, 4, 4, 3, 4 files | `head -c 8192 f \| od \| tr \| grep -q '00'`: under `pipefail`, `grep -q` exits at first match, `od` dies of SIGPIPE (141), the file is classified *text* — outcome depends on the process scheduler | Single `od\|awk` pass with no early-exiting consumer; `tests/test_binary.sh` asserts 8 runs are byte-identical |
| D2 | Binary garbage and NUL bytes inside the Markdown document | Consequence of D1 | Same fix; skip counter `binary` makes every rejection visible |
| D3 | A source root named like an excluded directory (`./dist`, `./out`, `./build`, …) collected **0 files and reported success** | `find "$root" -name out -prune` matches the starting point itself | `-mindepth 1` (probed, with a post-filter fallback for `find` builds lacking it) |

The rest of the audit: `.git`/`node_modules`/lock files collected by default (D4 → default excludes), silent symlink loss (D5 → counters + `-L`), LF-in-filename breaking Markdown (D6 → display sanitisation + sort invariant), every error exiting `1` (D7 → the 0/1/2/3/4 contract), version drift across files (D8 → single `VERSION` + test), `.bat` with LF and self-unpacking via `more +N` (D9/D10 → `.gitattributes` + thin launcher), untestable script (D11 → source guard), `0600` output permissions (D12 → umask), missing exclusion/budget/machine-readable features (D13–D15 → the v4 option surface), missing engineering scaffolding (D16 → tests/CI/CHANGELOG/installer), 19 s per 2 000 files (D17 → batching), shellcheck findings (D18 → lint policy), a 1 061-line marketing README (D19 → rewritten reference), and a lone `-` treated as an extension (D20 → validation).

The audit also lists **what was inspected and found correct** — the dynamic fence rule, the shorter-fence choice, `LC_ALL=C`, temp+`mv` atomicity, symlink write-through, output self-skip, the `\140` backtick constant, and dropping `du` for `stat`/`wc` — so the rewrite preserved working design instead of churning it.

## The twenty decisions

**DR-01 · One file, no build, no dependencies.** Deployment targets include production hosts and containers with no package manager and no network: `curl … > ctf.sh && chmod +x` must work. Cost: a 2 222-line file; compensated by strict section numbering (1…19) with banner separators and no cross-section dependencies. `ctf.ps1` is the single Windows file, symmetrically.

**DR-02 · Bash 4.2 as the floor.** CentOS/RHEL 7 fleets still exist. Banned constructs: `local -n` (4.3), `wait -n` (4.3), `mapfile -d` (4.4), `${v@Q}`/`${v@U}` (4.4), `EPOCHREALTIME`; empty arrays expand as `${arr[@]+"${arr[@]}"}` because bash 4.2 under `set -u` treats `"${arr[@]}"` as unbound. Control: `tests/test_meta.sh` greps the source for the banned patterns. Cost: batching passes arrays through globals and indices instead of namerefs.

**DR-03 · No pipeline may have an early-exiting consumer.** The D1 defect class, raised to a codebase-wide rule: no `grep -q`, no `grep -m1`, no terminal `head -n` on a data-producing pipeline. Checks that could exit early use `grep -c`/`awk` reading to EOF instead. Cost: reading the full 8 KiB window even when the first byte answered — negligible.

**DR-04 · Binary = NUL or control-byte density; never "high bytes".** The first v4 draft treated a dominance of bytes ≥ 0x80 as binary evidence and silently dropped a 12-byte CP1251 file — i.e. every non-English source. Final signals: any NUL in the first 8 KiB, or > 5 % C0 control bytes (excluding `\t \n \v \f \r`, including DEL). Cost (accepted knowingly): a sub-kilobyte high-entropy file without NUL can pass as text (~10⁻⁵ for 100 random bytes) — a *visible, reversible* error, versus the silent data loss of the alternative.

**DR-05 · Batch all metadata reads.** Profiling showed 4–6 forks per file (a first v4 draft was *slower* than v3: 39 s vs 19 s on 2 000 files). Batches of ≤200 files / ≤90 000 argv bytes: sizes via one `stat --printf`, binary classification via one `grep -IlZ`, lines/fence-runs/byte-sums via one multiplexed `awk` pass. Hot-path helpers return through `CTF_RET*` globals — zero subshells per file. Result: 19.0 s → 9.0 s. Control: determinism tests assert byte-identical output vs the unbatched implementation.

**DR-06 · Batch records put numbers first, path last, NUL-terminated.** A path may contain any byte except `/` and NUL — including TAB and LF (the D6 defect class). Any "key⇥value" encoding breaks on such names. Splitting on the first TAB for numbers and taking the remainder as the path is unambiguous whatever the path contains.

**DR-07 · Sort by "key⇥index", with an asserted invariant.** Sort tables carry indices, not paths; keys pass `sort_key` (TAB/LF/CR → space). After sorting, "output count = input count" is asserted; a mismatch warns and falls back to discovery order instead of silently losing files. This invariant is how D6 was originally caught. The same key normalisation runs on both platforms, so parity survives hostile names.

**DR-08 · `-mindepth 1` protects the source root.** The D3 fix, with a capability probe (POSIX `find` does not know `-mindepth`) and a post-filter fallback.

**DR-09 · Fence rule: count only true closing lines.** Only lines consisting *solely* of fence characters (≤3-space indent — exactly CommonMark's closing rule) extend the required fence; the emitted fence is one character longer, minimum 3, and **the shorter of the backtick/tilde options wins**. A file containing a 5-quote line gets a 6-quote fence; a file containing 3 tildes gets 3 backticks (tildes cannot close a backtick fence). Over-long fences would degrade highlighting and diffs.

**DR-10 · Three temp files; the body renders first.** Header counters and the TOC depend on which files survive binary filtering — knowable only after rendering. So: `BODY` first (recording what was actually emitted), then `HEAD` (title/metadata/TOC), then `cat HEAD BODY > FINAL` and an atomic `mv`. For `-o -`, `FINAL` goes to stdout and nothing else can — a draft that let `choose_fence`/`map_lang` print to stdout polluted the document, yielding the standing rule: **hot-path functions print nothing**.

**DR-11 · Temps live in the output directory and are self-excluded.** `mv` is atomic only within a filesystem, so temps must sit next to the destination — but then `ctf -o ./bundle.md .` would collect them (a real defect, caught by comparing against `ctf.ps1`). Fix: `.ctf-head.*`/`.ctf-body.*`/`.ctf-final.*` prefixes are recognised (`is_own_temp_file`, reason `temporary-file`) and additionally `-ef`-checked at render time.

**DR-12 · Positional slots fill in order; a directory is always the source.** The v1–v3 form keeps working, but when `-e` already filled the extension slot, a lone `./src` is the *source*, not a second extension (the draft silently scanned `.` instead). An argument naming an existing directory always takes the `SOURCE_DIR` slot. Control: the same table appears in README, `--help` and `tests/test_cli.sh`.

**DR-13 · The config file is data, not code.** The natural bash move — `source` the config — executes arbitrary code from a file that can be planted. Instead: line-wise `VAR=VALUE`, a 31-name `CTF_*` whitelist, one `printf -v` assignment, rejection of values containing `$(`, backtick, `;`, `|`, `&`, `<`, `>`, `$`, and refusal of group/world-writable files. There is no `eval` anywhere in the bash code (the only `eval` token in the file belongs to the embedded Perl HTTP transport). Cost: config cannot compute values — accepted, config stores settings, not logic.

**DR-14 · Self-update: validate before writing, write through the inode.** Download to a temp file; gate on size ≥ 4096 (error pages are small), a leading shebang, a clean `bash -n`, and cross-check the embedded version against remote `VERSION` (script wins, with a warning); back up as `ctf.sh.bak-<UTC>`; write via `cat > target` so ownership, mode and hard links survive; restore the backup on any write failure; refresh sibling `VERSION`/`ctf.ps1`/`ctf.bat` only when already present. Every step is covered by `tests/test_update.sh` against a local HTTP server. Full detail: [[Self-Update Guide]].

**DR-15 · `--check-update` returns 3 for "newer" *and* "unreachable".** One non-zero code for "the installed version is not confirmed current" makes it a drop-in CI gate. Cost: the exit code alone cannot distinguish the two — the always-printed `status=` field does. Accepted: for a gate, both mean the same thing.

**DR-16 · Windows: thin `.bat` + first-class `.ps1`, not a polyglot.** v3 embedded PowerShell inside the `.bat` and extracted it with `more +N` — unlintable, fragile to edits above the marker, and corrupting long lines and non-ASCII. Now `ctf.ps1` is a real script (parse-checked in CI) and `ctf.bat` is 68 lines of launcher. Line endings are pinned by `.gitattributes` (CRLF for `.bat`/`.ps1`) and policed by a CI job, because LF breaks `cmd.exe` labels and `goto`.

**DR-17 · Interface parity and byte-identical documents across platforms.** Every long option of `ctf.sh` has an alias in `ctf.ps1`; platform-forced exceptions are documented, not hidden (PowerShell names are case-insensitive, so `-e`/`-E` and `-v`/`-V` cannot both exist — `--exclude`/`--version` are long-form-only and `--verbose` maps to `-Trace`). Sorting is ordinal on both sides; content is copied byte-exact (no split/join normalisation); output is UTF-8 without BOM with explicit LF. Control: `tests/test_parity.sh` compares 21 option combinations byte-for-byte and mechanically asserts that all 43 portable long options bind without `MetadataError`.

**DR-18 · A two-tier lint policy.** Engine and installer must be clean at `shellcheck --severity=style`; tests at `--severity=warning` (the harness deliberately uses shared globals like `CTF_OUT`/`STAT` that style-level checks flag). Deliberate suppressions carry an explanatory inline directive (e.g. `# shellcheck disable=SC2053` at `glob_match`, where the unquoted pattern *is* the function) instead of a global `.shellcheckrc`.

**DR-19 · Counters and skip reasons are part of the output contract.** "Skipped: 5" is useless; the question this tool always gets is *"why is my file not in the document?"*. Every rejection carries a reason, surfaced three ways: the document's Skip reasons table, `--stats` (`skip_<reason>=N`), and `-v` per-file debug lines. The invariant `candidates = collected + skipped` is test-asserted — its violation is what exposed D6.

**DR-20 · Token estimate = `ceil(bytes / 4)`, labelled as an estimate everywhere.** A real tokenizer would be a dependency and a runtime cost (contra DR-01). 4 bytes/token is conservative for source code, so budgets under-fill rather than overflow; for CJK it under-counts tokens — recorded here as a known bias. Every surface says *estimated* (`Estimated tokens`, `est_tokens`, `~N est. tokens`).

## Patterns behind the decisions

Reading the twenty decisions together, four recurring commitments explain almost all of them:

1. **Silent wrongness is the only unacceptable failure.** Every decision that changed behaviour between drafts — D1's scheduler race, D3's zero-file success, D6's vanished file, the `-o -` stdout pollution, the symlink loss — was replaced not merely by a fix but by a *counter, a warning, or an invariant assertion*. If something is skipped, rejected or fallen back from, the document or stderr says so.
2. **Hostile inputs are the test suite.** Names with LF/TAB/backticks/`$(`, files made of fence characters, trees rooted at `dist`, configs planted world-writable, downloads that are HTML error pages — each is a fixture, not a hypothetical (see `tests/test_safety.sh`, the field report's 13-file adversarial battery, and this wiki's probe).
3. **Portability is a floor, not an aspiration.** bash 4.2, GNU-or-BSD userland with probed capabilities, PowerShell 5.1 — each floor is enforced mechanically (source-guard greps, capability probes, parser checks) rather than by memory.
4. **Honesty about limits is documentation.** The residual-limits list (sub-1 KiB entropy files, UTF-16, no update signatures, CJK estimate bias, `--config` not ported) lives in the repo next to the decisions — and this wiki reproduces it rather than papering over it ([[Security and Threat Model]], [[Windows Guide]]).

---

## See also

- [[Architecture]] — the structure these decisions produced
- [[Security and Threat Model]] — DR-13/DR-14 under threat analysis
- [[Changelog and Versioning]] — how the decisions shipped across releases
- [[Performance and Batching]] — DR-05/DR-06/DR-07 in depth
- [[Windows Guide]] — DR-16/DR-17 in operational terms
