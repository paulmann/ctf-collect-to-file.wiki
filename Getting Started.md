# Getting Started

From zero to your first aggregate document in about five minutes — on Linux, macOS or Windows. `ctf` collects the source files of a directory tree into a single Markdown (or JSON/JSONL/text) document, preserving relative paths; the classic uses are LLM context, cross-file review and auditable snapshots.

## Contents

- [Install](#install)
- [Verify](#verify)
- [Your first document](#your-first-document)
- [Reading the document](#reading-the-document)
- [The five commands that cover 90% of use](#the-five-commands-that-cover-90-of-use)
- [Where to go next](#where-to-go-next)
- [See also](#see-also)

---

## Install

**Linux / macOS** (bash 4.2+ required; macOS system bash 3.2 needs a newer one — see [[Installation and Deployment]]):

```bash
git clone https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file
make install                 # into ~/.local/bin
# no make? bash install.sh --prefix "$HOME/.local"
export PATH="$HOME/.local/bin:$PATH"   # if the installer hints this
```

> [!NOTE]
> Running the scripts *directly from the clone* (`./ctf.sh`) fails with `Permission denied` in v4.1.0 — the files are committed without the executable bit (a known open finding). Use `bash ctf.sh …`, or `make install` as above, which installs a working `ctf`.

**Windows** (PowerShell 7.6+ for the installer; the engine also runs on Windows PowerShell 5.1):

```powershell
git clone https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file
pwsh -NoLogo -NoProfile -NonInteractive -File .\install-ctf.ps1
# restart the terminal so the user PATH update applies
```

## Verify

```bash
ctf --version
```

```text
ctf v4.1.0
```

Optionally, look at what the tool detected on your machine (optional tools enable `--git`, `--dedup`, `--metadata` hashes and `--update`):

```bash
ctf --print-config .
```

## Your first document

```bash
mkdir -p /tmp/demo/src
printf '<?php\necho "hi";\n' > /tmp/demo/src/a.php
printf 'def f():\n    return 1\n' > /tmp/demo/src/b.py

ctf /tmp/demo -o /tmp/bundle.md      # every text file in the tree
```

```text
[INFO] Found 2 candidate file(s) in '/tmp/demo'.
[INFO] After filtering: 2 file(s) selected.
[INFO] Done: 2 file(s) written, 0 skipped.
[INFO] Output → /tmp/bundle.md (489 B), ~11 est. tokens
```

All progress goes to **stderr** — stdout and the document stay clean.

> [!TIP]
> Writing the document **inside** the scanned tree also works (`ctf /tmp/demo -o /tmp/demo/bundle.md`) and is handled safely — the tool's own temp files are skipped (reason `temporary-file`), and on re-runs the previous document never swallows itself (reason `output-file`). But the summary counters then include those skips, so for a first run put the output outside the tree, as above.

## Reading the document

`bundle.md` (real output, produced with `SOURCE_DATE_EPOCH=1760000000`):

````markdown
# Project Source Code Aggregate

| Field | Value |
|:------|:------|
| Generated (UTC) | 2025-10-09T08:53:20Z |
| Tool | ctf.sh v4.1.0 |
| Source | /tmp/demo |
| Extensions | * |
| Candidates | 2 |
| Collected | 2 |

---

### `src/a.php`

```php
<?php
echo "hi";
```

---

### `src/b.py`

```python
def f():
    return 1
```

---

## Summary

| Metric | Value |
|:-------|------:|
| Candidates | 2 |
| Collected | 2 |
| Skipped | 0 |
| Source bytes | 39 (39 B) |
| Estimated tokens | 11 |
````

Four things to notice:

1. **Paths stay relative** to the source root, each file under its own heading inside a language-tagged fence (the viewer does any highlighting — ctf supplies the tag).
2. **The header table** records provenance: when, with what version, from where, how many files.
3. **The summary** reconciles everything: `Candidates = Collected + Skipped`, byte totals, estimated tokens.
4. **If a file is missing**, the document itself explains why — a Skip reasons table appears whenever something was skipped (binary, excluded, too large, …).

## The five commands that cover 90% of use

```bash
# 1. everything git tracks or would track (honours .gitignore) — the LLM-context default
ctf --git all -o context.md .

# 2. only certain languages
ctf -e py,sql -o backend.md .

# 3. fit a context window (estimated tokens, ceil(bytes/4))
ctf --git all --token-budget 120000 -o context.md .

# 4. what WOULD be collected? (writes nothing)
ctf --stats .
ctf --dry-run -e py .

# 5. audit snapshot with per-file hashes, byte-reproducible
ctf --git all --metadata --no-timestamp -o snapshot.md .
```

## Where to go next

| You want… | Go to |
|:---|:---|
| Every option with defaults and exact behaviour | [[Options Reference]] |
| The md/json/jsonl/txt shapes, field by field | [[Output Formats]] |
| To understand why a file was skipped | [[Filtering and Selection]], [[Troubleshooting]] |
| To fit a model's context window precisely | [[Token Budgets and LLM Context]] |
| Windows specifics (launcher traps, option-name differences) | [[Windows Guide]] |
| Team defaults via a config file | [[Configuration Reference]] |
| To keep the tool current safely | [[Self-Update Guide]] |
| To assess it for a security-sensitive pipeline | [[Security and Threat Model]] |
| Committable, diffable snapshots and CI gates | [[Reproducibility and CI]] |
| To understand *why* it is built this way | [[Design Philosophy]], [[Architecture]] |

---

## See also

- [[Home]] — the wiki index
- [[Installation and Deployment]] — every install path, requirements, pinned versions
- [[Usage Guide]] — task-oriented recipes beyond the basics
- [[FAQ]] — short answers, including "is this related to Capture The Flag?" (no)
