# Reproducibility and CI

Two related guarantees make `ctf` usable inside pipelines. **Reproducibility**: with `--no-timestamp` (or `SOURCE_DATE_EPOCH`), identical input produces **byte-identical output**, so an aggregate can be committed, diffed and audited. **Scriptability**: `--stats`, `--dry-run`, `-o -` and a documented exit-code contract give CI everything it needs without parsing prose. This page shows both, with verified examples.

## Contents

- [Byte-identical output](#byte-identical-output)
- [Snapshot-and-diff workflow](#snapshot-and-diff-workflow)
- [Machine-readable interfaces](#machine-readable-interfaces)
- [CI patterns](#ci-patterns)
- [How the project itself uses CI](#how-the-project-itself-uses-ci)
- [See also](#see-also)

---

## Byte-identical output

Two switches remove the only nondeterministic element — the generation timestamp:

```bash
ctf --no-timestamp -o snapshot.md .            # omit the timestamp row entirely
SOURCE_DATE_EPOCH=1760000000 ctf -o snap.md .  # freeze "now" to a fixed Unix time
```

Verified by probe: two runs one second apart with `--no-timestamp` produced byte-identical files; `SOURCE_DATE_EPOCH=0` rendered exactly `| Generated (UTC) | 1970-01-01T00:00:00Z |` (both GNU `date -d @N` and BSD `date -r @N` are tried, so this works on Linux and macOS). `SOURCE_DATE_EPOCH` follows the standard reproducible-builds convention — set it from your VCS commit time and the snapshot is a pure function of the tree:

```bash
export SOURCE_DATE_EPOCH=$(git log -1 --format=%ct)
ctf --git all --metadata --no-header -o snapshot.md .
```

Everything else in the pipeline is already deterministic by construction:

- **Stable sort**: ties on `size`/`mtime` break on path, then discovery index (`key⇥index` tables); the runtime asserts "output count = input count" and falls back to discovery order with a warning rather than emitting a corrupt selection.
- **Deterministic binary detection**: a single `od|awk` pass with no early-exiting consumer — the v3 SIGPIPE/`pipefail` race that made six identical runs collect 3, 2, 4, 4, 3, 4 files is fixed and asserted by `tests/test_binary.sh` (8 byte-identical runs; re-verified by probe).
- **Fixed locale**: `LC_ALL=C` is exported at startup, so sort order and character classes never depend on the user's environment.
- **Fixed counters**: `candidates = collected + skipped` always holds.

> [!NOTE]
> Byte-parity extends **across platforms**: the PowerShell port writes UTF-8 without BOM with explicit LF and sorts with `StringComparer.Ordinal`, so documents produced on Windows and Linux match byte-for-byte (21 option combinations asserted by `tests/test_parity.sh`, run in CI whenever `pwsh` is present).

## Snapshot-and-diff workflow

Because output is reproducible, the aggregate itself becomes a diffable artefact:

```bash
# regenerate and compare
ctf --git all --metadata --no-timestamp -o docs/snapshot.md .
git diff --stat docs/snapshot.md
```

Useful for:

- **Audit trails** — commit `snapshot.md` per release; `--metadata` embeds `bytes · lines · sha256/12` per file, so any later claim about "what the source looked like" is checkable against the document.
- **Review packets** — one diff on one file replaces 20 file diffs; reviewers see content changes in context.
- **Drift detection** — a scheduled job regenerates the snapshot of a deployed tree and alerts on any diff.

## Machine-readable interfaces

| Interface | Shape | Use |
|:---|:---|:---|
| `--stats` | `key=value` lines: `candidates`, `collected`, `skipped`, `source_bytes`, `est_tokens`, `truncated_files`, `budget_dropped`, `duplicates`, then `skip_<reason>=N` (hyphens in reasons become underscores) | Gate on size/counters: `eval "$(ctf --stats .)"` then test `$est_tokens` |
| `--dry-run` | TSV per selected file: `path⇥lang⇥bytes⇥lines⇥sha256/12` (hash column needs `--metadata`/`--dedup`) | Inventory without writing; feed to other tools |
| `-o -` | The document on stdout, **nothing else** — all `[INFO]`/`[WARN]` lines stay on stderr | Pipe into `pbcopy`/`xclip`/`jq`/uploaders |
| `-F jsonl` | One JSON object per line | Stream through `jq` |
| `--check-update` | One line `local=… remote=… channel=… status=…`; exit `0` current, `3` newer-or-unreachable | Freshness gate |
| `--strict` | exit `4` when nothing was collected | Fail loudly on empty selections |
| Exit codes | `0/1/2/3/4` contract ([[Options Reference#exit-codes]]) | Standard CI handling |

## CI patterns

**Freshness gate** — fail when the pinned tool is stale or unverifiable:

```bash
ctf --check-update || { echo "ctf not confirmed current"; exit 1; }
```

**Context-size budget check** — refuse to grow the LLM context past the window:

```bash
eval "$(ctf --git all -e py,sql --stats .)"
if [ "$est_tokens" -gt 120000 ]; then
  echo "context too large: $est_tokens estimated tokens"
  exit 1
fi
```

**Snapshot regression** — the committed aggregate must match the tree:

```bash
ctf --git all --metadata --no-timestamp -o /tmp/snapshot.md .
if ! cmp -s /tmp/snapshot.md docs/snapshot.md; then
  echo "docs/snapshot.md is stale — regenerate and commit"
  exit 1
fi
```

**Review packet artefact** — upload the branch as one document:

```bash
ctf --git all --toc --metadata -o "review-${CI_COMMIT_SHA}.md" .
```

**Empty-selection guard** — a broken filter should fail the build, not ship an empty document:

```bash
ctf -e ts,tsx --strict -o bundle.md frontend/ || exit 1
```

## How the project itself uses CI

`.github/workflows/ci.yml` runs six jobs on every push/PR — a useful template if you fork or vendor `ctf`:

| Job | Platform | What it enforces |
|:---|:---|:---|
| `shellcheck` | ubuntu | `shellcheck --severity=style` clean on `ctf.sh`, `install.sh`, all tests (lint policy DR-18: engine at style severity, tests at warning, suppressions carry explanatory directives) |
| `bash-syntax` | ubuntu | `bash -n` on every `.sh` |
| `tests` | ubuntu + macos matrix | full suite with `--verbose`; on ubuntu `PWSH=/usr/bin/pwsh` enables the byte-parity test against `ctf.ps1` |
| `version-consistency` | ubuntu | `VERSION` == the `ctf.sh` constant == a `CHANGELOG.md` entry == the README badge |
| `powershell` | ubuntu | PowerShell parser accepts `ctf.ps1`; parity assertions |
| `line-endings` | ubuntu | `.bat`/`.ps1` are CRLF, `.sh`/`Makefile`/`.gitattributes` are LF |

bash-4.2 compatibility is checked **statically**: `tests/test_meta.sh` greps the source for `local -n`, `wait -n`, `mapfile -d`, `${v@Q}` — CI does not install bash 4.2. Note for anyone running the suite on a fresh clone: in v4.1.0 `test_meta.sh` fails on the known missing-exec-bit defect (`ctf.sh`/`install.sh` are mode `100644` in the index) — see [[Troubleshooting#permission-denied-on-a-fresh-clone]].

---

## See also

- [[Options Reference]] — `--stats`/`--dry-run`/`--strict` syntax and exact key names
- [[Output Formats]] — the shapes these interfaces emit
- [[Self-Update Guide]] — the `--check-update` gate in detail
- [[Performance and Batching]] — why large trees stay fast in pipelines
- [[Security and Threat Model]] — audit snapshots and integrity considerations
