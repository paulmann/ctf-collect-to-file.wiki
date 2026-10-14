# Filtering and Selection

What enters the document is decided by a layered filter chain: enumeration mode first (what becomes a *candidate*), then per-file selection (what becomes *collected*), with every rejection counted by reason. This page documents all layers with verified behaviour, the complete default-exclude lists, and the semantics of every pattern.

## Contents

- [The filter chain](#the-filter-chain)
- [Enumeration modes](#enumeration-modes)
- [Extension matching](#extension-matching)
- [Exclude and include globs](#exclude-and-include-globs)
- [Excluded directories](#excluded-directories)
- [Default excludes: the complete lists](#default-excludes-the-complete-lists)
- [Depth and size limits](#depth-and-size-limits)
- [Symlinks: three behaviours](#symlinks-three-behaviours)
- [Selection order and skip reasons](#selection-order-and-skip-reasons)
- [See also](#see-also)

---

## The filter chain

```mermaid
flowchart LR
    A["Enumeration<br/>find | git | files-from"] --> B["candidates"]
    B --> C["Selection<br/>type/symlink/permissions"]
    C --> D["Extension filter<br/>-e/--ext"]
    D --> E["Path filters<br/>exclude-dir → default globs → -E → -I"]
    E --> F["Size filters<br/>--max-size / --min-size"]
    F --> G["selected"]
    G --> H["Render-time skips<br/>output-file, binary, duplicate, token-budget"]
    H --> I["collected"]
```

Counters: `candidates` = enumerated files; `collected` + `skipped` = `candidates` (runtime-asserted invariant); render-time skips also count into `skipped`. Every rejection has a reason — the summary table in the document lists them, `--stats` prints `skip_<reason>=N`, `-v` logs `[DEBUG] skip (<reason>): <path>` per file.

## Enumeration modes

Exactly one of three; they differ in what can even become a candidate:

| Mode | Mechanism | Prunes excluded dirs | Sees ignored files | Notes |
|:---|:---|:---|:---|:---|
| Filesystem (default) | `find` with `-print0` | **before descent** (`-prune`) — a large `node_modules` costs nothing | n/a | `-mindepth 1` guarantees the source **root** is never excluded even when named `dist`, `build`, `out`, `target`, … (v3 defect D3, regression-tested; verified by probe). Without `-L`, symlinks are not enumerated at all. |
| `--git tracked` | `git ls-files --cached -z` | post-filter (`keep_file`) | no — index only | Outside a work tree: exit `2` |
| `--git all` | `git ls-files --cached --others --exclude-standard -z` | post-filter | untracked **and not git-ignored** | The most useful mode inside a repository: `.gitignore` does the filtering. Note the double protection: files git still lists (e.g. untracked `node_modules` when not git-ignored) are dropped by ctf's own default excludes with reason `excluded-dir` (probe-verified). |
| `--files-from FILE` | explicit list, newline- or NUL-separated (`-` = stdin) | post-filter | whatever you list | Relative paths resolve against `SOURCE_DIR`; absolute paths are used as-is. NUL separation is auto-detected by scanning the first 64 KiB. Symlinks in the list reach selection and are reported (`skip_symlink`). |

## Extension matching

`-e/--ext LIST` (repeatable, comma-separated; a leading dot is optional; matching is case-insensitive):

```bash
ctf -e php,js,ts .          # three extensions
ctf -e PHP -e .Js .         # same result, case/dot insensitive, repeatable
ctf --ext=py,pyi -o - .     # = form
```

Mechanics (`ext_match`, `ctf.sh:848-863`): the lowercased **base name** must end with `.<ext>` or equal `<ext>` exactly. Consequences, all verified:

- With no `-e`, **every** text file is a candidate for collection (binaries still skipped).
- Extensionless files (e.g. `Dockerfile`, `noext`) match only when no `-e` is given.
- `.env` matches `-e env` (the base name ends with `.env`); `config.d` matches `-e d`.
- An extension containing `/`, whitespace or wildcard characters (`*?[ ]`) is rejected at validation: exit `2`, `Invalid extension '…'. Use a simple extension without path or wildcard characters.`
- A positional `*` or `.*` does not set extensions — it means "all".

## Exclude and include globs

`-E/--exclude GLOB` and `-I/--include GLOB` use **bash pattern syntax**, and two details matter:

1. `*` **crosses `/`** — unlike shell filename globbing. `tests/*` matches `tests/unit/a.py` at any depth.
2. Each pattern is matched against the **relative path** *and* the **bare file name** — `-E '*.md'` excludes `docs/readme.md` via the basename match even though the pattern has no slash.

```bash
ctf -E 'tests/*' -E '*.md' -E 'docs/**' -o ctx.md .
ctf -I 'src/*' -o src-only.md .          # whitelist: everything else → not-included
```

Evaluation order inside `keep_file` (`ctf.sh:821-846`): exclude-dir globs → default file globs → user `-E` → user `-I`. The first match decides; reasons are `excluded-dir`, `default-exclude`, `exclude(<pattern>)` (the winning pattern is printed), `not-included`.

> [!NOTE]
> `-I` cannot rescue a file killed by an earlier layer: a path inside `node_modules` stays excluded even with `-I 'node_modules/keep/*'` while default excludes are on. Use `--no-default-excludes` and rebuild the filters you want.

## Excluded directories

`--exclude-dir NAME` (repeatable; comma-separated lists accepted) excludes a directory **name** at any depth:

```bash
ctf --exclude-dir legacy,tmp -o clean.md .
```

In filesystem mode these become `find -prune` expressions (no descent); in git/files-from modes they are post-filters (`*/NAME/*` and `NAME/*` globs built by `build_exclude_dir_globs`). The source root itself is never excluded in any mode.

## Default excludes: the complete lists

Applied unless `--no-default-excludes`. Print them at any time with `--list-default-excludes` (verified output header: `Default excluded directories (49):`, `Default excluded file globs (22):`).

**Directories (49)** — `ctf.sh:78-90`:

| Category | Names |
|:---|:---|
| VCS metadata | `.git` `.svn` `.hg` `.bzr` `.fossil-settings` |
| Dependencies | `node_modules` `bower_components` `jspm_packages` |
| Python environments/caches | `.venv` `venv` `virtualenv` `.tox` `.nox` `.eggs` `__pycache__` `.mypy_cache` `.pytest_cache` `.ruff_cache` `.ipynb_checkpoints` |
| JVM/infra | `.gradle` `.m2` `.sbt` `.terraform` `.terragrunt-cache` |
| Build output | `build` `dist` `out` `output` `release` `target` `obj` |
| Frontend build caches | `.next` `.nuxt` `.svelte-kit` `.output` `.turbo` `.parcel-cache` `.vite` |
| Package caches | `.cache` `.npm` `.yarn` `.pnpm-store` |
| Coverage | `coverage` `htmlcov` `.nyc_output` |
| IDE | `.idea` `.vscode` `.vs` `.settings` |

**File globs (22)** — `ctf.sh:91-95`:

| Category | Globs |
|:---|:---|
| Minified/generated JS/CSS | `*.min.js` `*.min.css` `*.map` `*.bundle.js` `*.chunk.js` |
| Lock files | `package-lock.json` `yarn.lock` `pnpm-lock.yaml` `composer.lock` `poetry.lock` `Gemfile.lock` |
| Compiled/binary artefacts | `*.pack` `*.idx` `*.pyc` `*.pyo` `*.class` `*.o` `*.a` `*.so` `*.dylib` `*.dll` `*.exe` |

Two behaviours worth repeating because they surprise people (both probe-verified):

- **The source root is never excluded.** `ctf js ./dist` scans `./dist` normally — only directories *below* the root match the list.
- Glob matching also tests the **bare file name**, so `foo.map` is excluded at any depth.

## Depth and size limits

| Option | Semantics | Counter behaviour |
|:---|:---|:---|
| `-d/--max-depth N` | `find -maxdepth N` below the source root; `0` = unlimited | Files below the depth are never candidates — **no** skip counter |
| `--max-size SIZE` | Skip files larger than SIZE | reason `too-large` |
| `--min-size SIZE` | Skip files smaller than SIZE | reason `too-small` |

`SIZE` = a byte count with an optional suffix `K`, `M`, `G`, `T` (case-insensitive; a trailing `i`/`b`/`ib` is tolerated): `512`, `64K`, `2M`, `1G`. Units are binary: `1K` = 1024 (`parse_size`, `ctf.sh:223-238`; verified `12K` → 12288). Invalid sizes exit `2`.

## Symlinks: three behaviours

Verified matrix — the behaviour genuinely differs per enumeration mode:

| Situation | Filesystem mode (default) | Filesystem + `-L` | `--git` / `--files-from` |
|:---|:---|:---|:---|
| Symlink to a file | **Not enumerated** — invisible in every counter | Followed; content collected | Listed → selection → skipped with reason `symlink` (without `-L`) |
| Symlink to a directory | Not descended | Descended; contents collected | Paths under it only appear if the enumeration lists them |
| Broken symlink | Not enumerated | Candidate (matches `-type l`); skipped `non-regular` | Skipped `missing`/`non-regular` |

> [!IMPORTANT]
> README §6 says symlinks are "skipped by default and reported as `skip_symlink` — never silently". That is precisely true for `--git`/`--files-from` enumeration (and the repository's own test asserts it via `--files-from`). In default filesystem mode, `find -type f` never emits symlinks, so there is nothing to report — a symlinked file is absent from candidates altogether. Use `-L` or `--files-from` when symlinks matter.

## Selection order and skip reasons

Full decision order of `select_files` (`ctf.sh:1627-1657`) — the first matching rule wins:

1. `directory` — a directory appeared in the list
2. `missing` — listed but does not exist
3. `symlink` — symlink without `-L`
4. `non-regular` — device/socket/FIFO/broken link
5. `unreadable` — no read permission (also `[WARN] Skip (unreadable): …`)
6. `temporary-file` — one of ctf's own `.ctf-head/.ctf-body/.ctf-final` files in the output directory
7. `extension` — `-e/--ext` mismatch
8. exclude-dir → `excluded-dir`; default globs → `default-exclude`; user `-E` → `exclude(<pat>)`; user `-I` mismatch → `not-included`
9. `too-large` / `too-small`

Render-time reasons (added later in the pipeline): `output-file` (the document itself, identity-checked with `-ef`), `binary`, `duplicate` (`--dedup`), `token-budget` (`--budget-action drop`).

The complete dictionary with fixes: [[Troubleshooting#skip-reason-dictionary]].

---

## See also

- [[Options Reference]] — syntax of every filter option
- [[Token Budgets and LLM Context]] — the last filter: the budget
- [[Security and Threat Model]] — why untrusted trees need `--dry-run` first
- [[Usage Guide]] — filter recipes for common tasks
- [[Windows Guide]] — default-exclude delta in the PowerShell port
