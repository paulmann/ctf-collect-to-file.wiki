# Performance and Batching

On large trees, process creation — not I/O — dominates `ctf`'s runtime. v3 forked three to four subprocesses per file (~20 ms/file measured by the author in a container); v4 batches every metadata read, leaving exactly **one per-file process**: the `cat` that copies content. Result: 2 000 small files went from 19.0 s to 9.0 s (author's measurement, 2-CPU container). This page explains the batching architecture, the record format that makes it safe for hostile file names, and how to keep big runs fast.

## Contents

- [Where the time goes](#where-the-time-goes)
- [The batching architecture](#the-batching-architecture)
- [Batch record format](#batch-record-format)
- [No subshells in the hot path](#no-subshells-in-the-hot-path)
- [Pruning before descent](#pruning-before-descent)
- [Measured numbers](#measured-numbers)
- [Tuning guide](#tuning-guide)
- [See also](#see-also)

---

## Where the time goes

A naive per-file pipeline needs, for every file:

| Operation | Naive cost | v4 cost |
|:---|:---|:---|
| size | one `stat` fork | one `stat --printf` per ≤200 files |
| binary verdict | one `od \| awk` pipeline (2 forks) | one `grep -IlZ` per ≤200 files (1 fork) |
| lines / fence runs / byte sum | one `awk` fork | one multiplexed `awk` pass per ≤200 files |
| content copy | one `cat` | one `cat` (unchanged — the only per-file process left) |
| helper return values | command substitution = one subshell each | returned through globals (`CTF_RET*`) — zero forks |

The source comment (`ctf.sh:1396-1402`) states the design rule: *"Process creation dominates the runtime on a large tree… All three are batched here, so the per-file cost drops to the single `cat` that copies content."*

## The batching architecture

Section 15b (`ctf.sh:1411-1609`) maintains four caches, filled in batch passes:

| Cache | Filled by | When |
|:---|:---|:---|
| `CTF_SIZE_CACHE` | `batch_sizes` — `stat --printf '%s\t'` over NUL-separated path lists (GNU), per-file `stat_size` fallback otherwise | right after discovery, for **all** candidates (filters and `--sort size` need sizes) |
| `CTF_MTIME_CACHE` | `batch_mtimes` | only when `--sort mtime` |
| `CTF_TEXT_CACHE` | `batch_binary` — one `grep -IlZ` per batch when the capability probe succeeded; otherwise chunked `od\|awk` | before rendering, for selected files |
| `CTF_SCAN_CACHE` | `batch_scan` — a single `awk` program reading many files, emitting `lines mb mt bsum ctrl` per file | before rendering, for selected files |

Batch caps: **200 files** (`CTF_BATCH_FILES`) or **90 000 accumulated argv bytes** (`CTF_BATCH_ARGV_BYTES`) per child process, whichever comes first — this keeps every invocation under OS argument-length limits even with pathologically long paths.

`grep -IlZ` deserves its own note: `-I` skips files grep considers binary (NUL-bearing), `-l` prints only names, `-Z` terminates each with NUL. One process classifies a whole batch. The capability probe (`ctf.sh:430-445`) verifies the behaviour live at startup — with a file that really contains a NUL byte, because a control-char-only probe file would be *text* for `grep -I` and produce a false negative. `--print-config` reports the result as `grep_IZ=0|1`.

## Batch record format

Batch output records are NUL-separated with **numbers first and the path last** (decision DR-06):

```text
<lines> <mb> <mt> <bsum> <ctrl> <path>\0<lines> …
```

The reason is hostile file names: a path may legally contain TAB, space or even newline — but never NUL. Putting the path last and splitting on NUL means no file name can corrupt a record, and no sanitisation is needed at this layer (display sanitisation happens later, at render time only).

## No subshells in the hot path

Hot-path helpers return through **globals** instead of stdout: `map_lang` → `CTF_RET_LANG`, `choose_fence` → `CTF_RET_FENCE`, `rel_of`/`sanitize_display`/`md_anchor` → `CTF_RET`. One command substitution per file costs one fork; the source comment (`ctf.sh:1617-1619`) notes that on a 10 000-file tree that is seconds of pure fork overhead. Bash-level string operations (`${var//…}`) replace external `sed`/`tr` calls wherever possible — e.g. `human_size` is pure arithmetic (no `bc`, no `awk`) precisely because it runs per file in metadata and txt headings.

Correctness is not traded for speed: batched output is asserted **byte-identical** to the unbatched implementation by the determinism tests, and the sort invariant ("output count = input count") is checked at runtime with a discovery-order fallback (`sort_selection`).

## Pruning before descent

The cheapest file is the one never listed. In filesystem mode, excluded directories become `find … \( -name node_modules -o -name .git -o … \) -prune -o …` expressions, so `find` never descends into them — a monorepo with a 50 000-file `node_modules` pays nothing for it. `--max-depth` becomes `-maxdepth` for the same reason. Only in `--git`/`--files-from` modes is exclusion a post-filter (`keep_file`), because the list arrives pre-enumerated.

## Measured numbers

**Author's measurements** (README §14, container with 2 CPU — cited as published, not re-measured on identical hardware):

| Tree | v3.1.0 | v4.0.0 |
|:---|---:|---:|
| 2 000 small JS files | 19.0 s | 9.0 s |
| 600 files / 13 MiB | — | 2.7 s |

**This wiki's research sandbox** (different environment; informational): 600 generated JS files (~12 KB each, ~7 MiB total) collected to a 6.4 MB Markdown document in **2.95 s** — the same order as the published figure, with the `grep_IZ` and `stat_printf` fast paths active and no `file(1)` installed.

Scaling model: with batching, cost ≈ (candidates / 200) metadata forks + (collected) `cat` forks + byte throughput. Both terms are linear; nothing in the pipeline is quadratic (no per-file rescans, no repeated directory walks — the selection is sorted once through temp tables).

## Tuning guide

Practical levers when a run feels slow, in order of impact:

1. **Prune earlier, not later.** `--exclude-dir` and the default excludes cost nothing in filesystem mode; listing files and filtering them afterwards does. Check `--print-config .` → `grep_IZ=1`, `stat_printf=1` — zeros mean degraded fallbacks (e.g. BSD vs GNU `stat`).
2. **Use `--git all` inside repositories.** Git's index enumeration skips ignored trees entirely — often far fewer candidates than a filesystem walk of the same tree.
3. **Cap the input.** `-d/--max-depth`, `--max-size`, `-e/--ext` reduce candidates before any metadata is read.
4. **Skip hashes you don't need.** `--dedup`/`--metadata` add one `sha256sum` fork per collected file — the one remaining per-file extra process when enabled.
5. **Batch sizes are constants, not options.** `CTF_BATCH_FILES=200` / `CTF_BATCH_ARGV_BYTES=90000` are internal (`ctf.sh:1411-1412`); raising them trades fork count against argv limits — the defaults are conservative by design and are not user-configurable.
6. **Watch skip counts, not just wall time.** `--stats` tells you whether the work went into collecting or into discarding: a huge `skip_binary` or `skip_extension` count means discovery is enumerating far more than you use — narrow at the source.

---

## See also

- [[Architecture#batched-metadata-reads]] — where batching sits in the pipeline
- [[Design Philosophy]] — DR-05/DR-06/DR-07: batching, record format, sort invariant
- [[Filtering and Selection]] — pruning semantics per enumeration mode
- [[Reproducibility and CI]] — determinism guarantees that batching must not break
