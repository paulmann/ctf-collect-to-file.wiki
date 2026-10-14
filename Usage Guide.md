# Usage Guide

Task-oriented recipes for `ctf`, from the everyday to the pipeline-ready. Every command on this page was executed against v4.1.0 (commit `c251daf`) during research; sample outputs are real (trimmed where noted). For the full option surface see [[Options Reference]]; for why files went missing see [[Troubleshooting]].

## Contents

- [The mental model](#the-mental-model)
- [Everyday collections](#everyday-collections)
- [LLM context assembly](#llm-context-assembly)
- [Code review packets](#code-review-packets)
- [Machine-readable workflows](#machine-readable-workflows)
- [Working with explicit file lists](#working-with-explicit-file-lists)
- [Inspecting before collecting](#inspecting-before-collecting)
- [Two invocation styles](#two-invocation-styles)
- [See also](#see-also)

---

## The mental model

One sentence: **`ctf` walks a tree, filters it, and concatenates the survivors into one document — telling you exactly what it skipped and why.**

```text
ctf [OPTIONS] [EXTENSION] [SOURCE_DIR] [OUTPUT_FILE]
      │           │            │             │
      │           │            │             └─ default: all-<ext>-files.md / All-Project-Files.md
      │           │            └─ default: current directory
      │           └─ default: every text file
      └─ filters, format, budget, metadata…
```

The document always ends with a Summary + Skip reasons table — read it first whenever the result surprises you.

## Everyday collections

```bash
# every PHP file under ./src into result.md
ctf php ./src result.md

# several extensions (comma list or repeated -e)
ctf -e php,js,ts -o bundle.md ./src
ctf -e php -e js -e ts -o bundle.md ./src

# every text file in the tree (binaries auto-skipped)
ctf -o everything.md ./project

# everything the repository tracks or would track (.gitignore does the filtering)
ctf --git all -o context.md .

# to stdout and into the clipboard (-o - keeps stdout clean; [INFO] goes to stderr)
ctf -e py -o - . | pbcopy        # macOS
ctf -e py -o - . | xclip         # Linux X11
ctf -e py -o - . | wl-copy       # Linux Wayland
```

## LLM context assembly

The budget workflow — measure, then cut to size (mechanics: [[Token Budgets and LLM Context]]):

```bash
# 1. how big is the whole selection?
ctf --git all --stats . | grep est_tokens

# 2. fit it into 120k estimated tokens, truncating stragglers at line boundaries
ctf --git all --token-budget 120000 -o context.md .

# 3. or keep files whole-or-absent, newest first
ctf --git all --sort mtime --token-budget 120000 --budget-action drop -o context.md .
```

Useful companions:

```bash
# keep one generated monster from eating the window
ctf --git all --max-size 64K --token-budget 120000 -o context.md .

# cap every file at its first 200 lines
ctf --git all --truncate-lines 200 -o context.md .

# only the languages that matter
ctf --git all -e py,sql,yaml --token-budget 120000 -o context.md .
```

> [!TIP]
> `--git all` is usually the right enumeration inside a repository: tracked + untracked-but-not-ignored files, so `.gitignore` filters build output for you, and ctf's own default excludes catch whatever the `.gitignore` missed (both layers verified).

## Code review packets

One document beats twenty diffs when the branch is structural:

```bash
# what the branch touched, as one reviewable document
git diff --name-only main...HEAD > /tmp/changed.txt
ctf --files-from /tmp/changed.txt --toc --line-numbers -o review.md .

# the full state of the touched subsystem, with a table of contents
ctf -I 'src/Api/*' --toc -o api-review.md .
```

`--line-numbers` renders `%6d| ` prefixes (real output; outer fence extended to four backticks so the inner block survives):

````text
### `src/b.py`

```python
     1| def f():
     2|     return 1
```
````

## Audit snapshots

Reproducible, hash-annotated, committable (details: [[Reproducibility and CI]]):

```bash
# freeze time from the commit, hash every file, dedupe identical copies
SOURCE_DATE_EPOCH=$(git log -1 --format=%ct) \
  ctf --git all --metadata --dedup --no-header -o audit-$(git rev-parse --short HEAD).md .
```

Each file section carries its proof line:

```text
<!-- 17 bytes · 2 lines · 17 B · sha256:ed57dc9acc3b -->
```

Regenerating the command on the same commit yields a byte-identical document — `cmp` them to prove nothing drifted.

## Machine-readable workflows

```bash
# JSON: one object with a files[] array (schema in Output Formats)
ctf -F json --metadata -o files.json .
jq -r '.files[] | select(.bytes > 10000) | .path' files.json

# JSONL: stream per-file objects
ctf -F jsonl -o - . | jq -r 'select(.lang == "python") | .path'

# stats for scripts: key=value lines, safe to eval
eval "$(ctf -e py --stats .)"
echo "$collected files, $est_tokens estimated tokens"

# plain text for grep/diff pipelines
ctf -F txt -o snapshot.txt . && grep -n '=====' snapshot.txt
```

## Working with explicit file lists

`--files-from FILE` (repeatable; `-` reads stdin; newline- or NUL-separated, auto-detected):

```bash
# from find with exotic names (NUL-safe)
find . -name '*.conf' -print0 | ctf --files-from - -o confs.md .

# from a CI manifest, relative to a different root
ctf --files-from manifest.txt /srv/app -o release-sources.md

# absolute paths in the list are honoured as-is
```

Listed paths that turn out to be symlinks are reported (`skip_symlink`) rather than vanishing — unlike filesystem mode, where symlinks are never enumerated without `-L` ([[Filtering and Selection#symlinks-three-behaviours]]).

## Inspecting before collecting

Three zero-risk commands (nothing is written):

```bash
ctf --stats ./src                        # counters only
ctf --dry-run -e py ./src                # TSV: path, lang, bytes, lines, sha256/12 (hash needs --metadata/--dedup)
ctf --dry-run --metadata ./src | sort -k3,3nr | head   # the 10 largest files that would go in
```

Real `--dry-run` output:

```text
src/b.py	python	22	2	5b76d0962c09
src/big.py	python	31	10	e24df29b6f00
```

And `-v` turns on the firehose — every skip with its reason:

```bash
ctf -v -e py ./src 2>&1 >/dev/null | grep 'skip' 
# [DEBUG] skip (extension): src/a.php
# [DEBUG] skip (binary): data/blob
```

## Two invocation styles

The legacy positional form (v1–v3 compatible) and the modern option form are equivalent; slot filling decides (full rules: [[Options Reference#positional-arguments-and-slot-filling]]):

| Invocation | Extension | Source | Output |
|:---|:---|:---|:---|
| `ctf php ./src out.md` | php | ./src | out.md |
| `ctf -e php ./src` | php | ./src | `all-php-files.md` |
| `ctf ./src` | — | ./src | `All-Project-Files.md` |
| `ctf -e php -o out.md ./src` | php | ./src | out.md |

An argument naming an **existing directory** always lands in the source slot — that is what makes `ctf -e php ./src` mean "extension php, source ./src" instead of "two extensions".

---

## See also

- [[Getting Started]] — installation and the very first run
- [[Options Reference]] — every flag, default and validation rule
- [[Output Formats]] — what the four formats look like, field by field
- [[Token Budgets and LLM Context]] — budget arithmetic and strategies
- [[Filtering and Selection]] — precise semantics of every filter
