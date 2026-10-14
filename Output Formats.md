# Output Formats

`ctf` writes one of four document formats — Markdown (default), JSON, JSONL and plain text — plus four content-rendering styles that modify what a collected file looks like inside them. Every sample on this page is **real output** produced by `ctf` v4.1.0 at commit `c251daf` from this two-file tree:

```text
src/a.php   <?php⏎echo "hi";⏎                (17 bytes)
src/b.py    def f():⏎    return 1⏎           (22 bytes)
```

## Contents

- [Format overview](#format-overview)
- [Markdown document anatomy](#markdown-document-anatomy)
- [JSON](#json)
- [JSONL](#jsonl)
- [Plain text](#plain-text)
- [Content rendering options](#content-rendering-options)
  - [--lang-style (default fenced)](#--lang-style-default-fenced)
  - [--line-numbers](#--line-numbers)
  - [--truncate-lines N](#--truncate-lines-n)
  - [--strip-bom](#--strip-bom)
  - [--heading-level N and --path-style](#--heading-level-n-and---path-style)
  - [Token-budget truncation — real example](#token-budget-truncation--real-example)
- [Language tags](#language-tags)
- [Sizes, tokens and counters](#sizes-tokens-and-counters)
- [Divergences and deliberate omissions](#divergences-and-deliberate-omissions)
- [See also](#see-also)

---

## Format overview

| Format | `-F` value | One… | Machine-readable | Header block | Summary block | Typical use |
|:---|:---|:---|:---|:---|:---|:---|
| Markdown | `md` (or `markdown`) | …document with headings, fences, tables | No (human/LLM-oriented) | yes (title + metadata table) | yes (metrics + skip reasons) | LLM context, review, audits |
| JSON | `json` | …object `{"tool",…,"files":[…]}` | yes | folded into the object | no | tool pipelines |
| JSON Lines | `jsonl` | …object per line, no wrapper | yes, streamable | no | no | `jq`, incremental processing |
| Plain text | `txt` (or `text`) | …document with `=====` separators | grep/diff-friendly | yes (plain lines) | yes (one `key=value` line) | diff-based review, terminals |

Format selection also changes the **default output name** suffix: `all-py-files.md` → `.json` / `.jsonl` / `.txt` when `-o` is not given.

## Markdown document anatomy

Command:

```bash
SOURCE_DATE_EPOCH=1760000000 ctf -e php,py --metadata --toc -o md.md .
```

Real output (complete):

````markdown
# Project Source Code Aggregate

| Field | Value |
|:------|:------|
| Generated (UTC) | 2025-10-09T08:53:20Z |
| Tool | ctf.sh v4.1.0 |
| Source | /tmp/of |
| Extensions | php,py |
| Candidates | 2 |
| Collected | 2 |

---

## Table of contents

- [`src/a.php`](#srcaphp)
- [`src/b.py`](#srcbpy)

---

### `src/a.php`

<!-- 17 bytes · 2 lines · 17 B · sha256:ed57dc9acc3b -->

```php
<?php
echo "hi";
```

---

### `src/b.py`

<!-- 22 bytes · 2 lines · 22 B · sha256:5b76d0962c09 -->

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

Anatomy, block by block:

| Block | Controlled by | Notes |
|:---|:---|:---|
| Title heading | `--title`, `--heading-level` | Rendered two levels above file headings (floor 1): with the default heading level 3 the title is `# …` |
| Metadata table | `--no-header`, `--no-timestamp` | Rows: Generated (UTC), Tool, Source (absolute), Extensions (`*` when unset), Candidates, Collected. The header is emitted **after** the body is rendered, so counters are final |
| Table of contents | `--toc` | GitHub-slug anchors: `` ### `src/a.php` `` → `#srcaphp` (lowercase; backticks, dots and slashes removed) |
| File section | `--heading-level`, `--path-style` | Heading `### ` + path in backticks (raw, without backticks, if the name itself contains one); `abs` prints absolute paths |
| Metadata comment | `--metadata` | `<!-- bytes · lines · human size · sha256:12hex -->`; the hash appears only when `sha256sum`/`shasum` exists |
| Code block | `--lang-style`, fence computation | Fence length/character computed per file so content can never escape (see [[Security and Threat Model]]) |
| Budget marker | `--token-budget` | `<!-- truncated to fit the token budget -->` after a truncated file |
| Separator | — | `---` after every file section |
| Summary | `--no-summary` | Metrics table + conditional rows (Truncated files, Dropped by token budget, Duplicates omitted — printed only when > 0) + **Skip reasons** table (only when something was skipped) |

## JSON

Command: `ctf -F json --metadata --no-timestamp -o out.json .` — real output (pretty-printed here with `python3 -m json.tool`; ctf writes it compact, on one line):

```json
{
    "tool": "ctf.sh",
    "version": "4.1.0",
    "source": "/tmp/of",
    "generated": "",
    "files": [
        {
            "path": "src/a.php",
            "lang": "php",
            "bytes": 17,
            "lines": 2,
            "sha256": "ed57dc9acc3b34260499d2fe311a025cddc492ba21e61f0829014c409c6027d2",
            "content": "<?php\necho \"hi\";\n"
        },
        {
            "path": "src/b.py",
            "lang": "python",
            "bytes": 22,
            "lines": 2,
            "sha256": "5b76d0962c09ab4ee309fac65fad3568c97abdec983b405146ae3e86a235e352",
            "content": "def f():\n    return 1\n"
        }
    ]
}
```

Schema:

| Field | Type | Present | Meaning |
|:---|:---|:---|:---|
| `tool` | string | always | `ctf.sh` (or `ctf.ps1` on Windows) |
| `version` | string | always | Engine version |
| `source` | string | always | Absolute source root |
| `generated` | string | always | ISO-8601 UTC timestamp; empty string with `--no-timestamp` |
| `files[].path` | string | always | Path per `--path-style` |
| `files[].lang` | string | always | Language tag (see below) |
| `files[].bytes` | number | always | Source file size in bytes |
| `files[].lines` | number | always | Line count |
| `files[].sha256` | string | with `--metadata` or `--dedup` | Full 64-hex SHA-256 |
| `files[].content` | string | always | JSON-escaped file content |

Content escaping rules (verified by round-trip probe):

- `"` `\` are escaped; `\t`, `\r`, `\n` become their escape sequences; records are joined with `\n`.
- C0 control characters **other than** `\t \n \r` are removed (`tr -d '\000-\010\013\014\016-\037'`) — JSON cannot carry them unescaped and source text never contains them. A file containing `\x01` round-trips with that byte gone and everything else byte-exact.
- CRLF files keep their `\r\n` (escaped, not normalised).
- Escaping is per-character in `awk`; a `gsub`-based approach would double-process backslashes — the source comment documents this trap (`ctf.sh:340-344`).

> [!NOTE]
> `--no-header`/`--no-summary`/`--toc` do not affect JSON output: the wrapper object is the header, and there is no summary. Per-file options (`--line-numbers`, `--truncate-lines`, `--strip-bom`, `--token-budget`) do apply to `content`.

## JSONL

Command: `ctf -F jsonl --no-timestamp -o out.jsonl .` — real output (complete, one object per line, no wrapper):

```json
{"path":"src/a.php","lang":"php","bytes":17,"lines":2,"content":"<?php\necho \"hi\";\n"}
{"path":"src/b.py","lang":"python","bytes":22,"lines":2,"content":"def f():\n    return 1\n"}
```

Same per-file schema as JSON (`sha256` with `--metadata`/`--dedup`), streamable and `jq`-friendly:

```bash
ctf -F jsonl --git all -o - . | jq -r 'select(.bytes > 10000) | .path'
```

## Plain text

Command: `SOURCE_DATE_EPOCH=1760000000 ctf -F txt -o out.txt .` — real output (complete):

```text
Project Source Code Aggregate
generated: 2025-10-09T08:53:20Z
tool:      ctf.sh v4.1.0
source:    /tmp/of
collected: 2 of 2 candidate(s)

================================================================================

===== src/a.php (php, 17 B) =====
<?php
echo "hi";

===== src/b.py (python, 22 B) =====
def f():
    return 1

================================================================================
candidates=2 collected=2 skipped=0 source_bytes=39 est_tokens=11
```

No Markdown at all: a title block, one `===== path (lang, size) =====` separator per file, verbatim content, and a single `key=value` summary line — convenient for `diff`, `grep` and diff-based review tools.

## Content rendering options

How a collected file's bytes appear inside the document. All examples real (source `src/b.py` above).

### `--lang-style` (default `fenced`)

| Style | Rendering |
|:---|:---|
| `fenced` | Computed fence + language tag; content verbatim; closing fence always on its own line even if the file lacks a trailing newline |
| `indent4` | Every content line indented by 4 spaces; no fences (indented code block) |
| `none` | Content verbatim; no fences; sections separated by blank line + `---` |

`indent4` real output:

```markdown
### `src/b.py`

    def f():
        return 1

---
```

### `--line-numbers`

Prefix format `%6d| ` (six-character right-aligned number, pipe, space), applied inside the fence. Real output (outer fence extended to four backticks so the inner block survives):

````markdown
### `src/b.py`

```python
     1| def f():
     2|     return 1
```
````

### `--truncate-lines N`

Keeps at most `N` content lines per file (`0` = all). Interacts with `--token-budget`: per file, the stricter limit wins.

### `--strip-bom`

Removes a leading UTF-8 BOM (`EF BB BF`) from each file's content. Without it, the BOM is copied verbatim (verified).

### `--heading-level N` and `--path-style`

`N` (1–6, default 3) sets the file-heading depth; `--path-style abs` prints absolute paths in headings, TOC and JSON `path` fields.

### Token-budget truncation — real example

`src/big.py` = 10 lines (`l1`…`l10`, 31 bytes), `src/b.py` as above; command `ctf -e py --token-budget 5 --no-timestamp -o bud.md .` (real output, outer fence extended):

````markdown
### `src/b.py`

```python
def f():
```

<!-- truncated to fit the token budget -->

---

## Summary

| Metric | Value |
|:-------|------:|
| Candidates | 3 |
| Collected | 1 |
| Skipped | 2 |
| Source bytes | 22 (22 B) |
| Estimated tokens | 5 |
| Truncated files | 1 |
| Dropped by token budget | 1 |

**Skip reasons**

| Reason | Count |
|:-------|------:|
| extension | 1 |
| token-budget | 1 |
````

Reading it: in `path` order `src/b.py` came first; its estimate (6) exceeded the budget (5), so it was truncated to 1 line (allowed bytes = 5 × 4 = 20; average line = 11 bytes → 1 line kept). `src/big.py` (estimate 8) found an exhausted budget and was dropped. `src/a.php` was skipped for `extension` (`-e py`). Mechanics in [[Token Budgets and LLM Context]].

## Language tags

`map_lang` (`ctf.sh:487-583`) picks the tag after the fence. Two layers: **special file names first** (case-insensitive), then the extension table; an unknown extension becomes the tag itself when it matches `^[a-z0-9_+.-]+$`, otherwise the fence gets no tag.

Special names:

| File name (prefix/exact) | Tag |
|:---|:---|
| `Dockerfile*`, `Containerfile*` | `dockerfile` |
| `Makefile*`, `GNUmakefile*` | `makefile` |
| `Jenkinsfile*` | `groovy` |
| `CMakeLists.txt` | `cmake` |
| `Rakefile`, `Gemfile`, `Guardfile`, `Vagrantfile`, `Podfile`, `Berksfile` | `ruby` |
| `README`, `LICENSE`, `CHANGELOG`, `AUTHORS`, `CONTRIBUTORS`, `NOTICE`, `COPYING` | `markdown` |
| `.gitignore`, `.gitattributes`, `.dockerignore`, `.npmignore`, `.editorconfig`, `.env` | `text` |

Extension table (complete, grouped by resulting tag):

| Tag | Extensions |
|:---|:---|
| `bash` | sh, bash, zsh, ksh, fish, bashrc, bash_profile, profile, env, envrc |
| `batch` | bat, cmd |
| `powershell` | ps1, psm1, psd1 |
| `python` | py, pyw, pyi |
| `ruby` | rb |
| `perl` | pl, pm, t |
| `php` | php, php3, php4, php5, php7, php8, phtml |
| `javascript` | js, mjs, cjs |
| `typescript` / `tsx` / `jsx` | ts / tsx / jsx |
| `vue` / `svelte` | vue / svelte |
| `html` | html, htm, xhtml |
| `xml` | xml, xsl, xsd, rss, atom, svg, plist, wsdl, pom |
| `css` / `scss` / `sass` / `less` | css / scss / sass / less |
| `json` | json, jsonc, json5, jsonl, ndjson, har |
| `yaml` / `toml` | yaml, yml / toml |
| `ini` | ini, cfg, conf, config, properties |
| `sql` `go` `rust` `java` `swift` `lua` `dart` `nim` `zig` | same-name extensions (rs → `rust`, jl → `julia`) |
| `c` | c, **h** |
| `cpp` | cpp, cc, cxx, c++, cp, hh, hpp, hxx, h++, tpp |
| `objectivec` | m, mm |
| `kotlin` | kt, kts |
| `groovy` | groovy, gvy, gradle |
| `scala` | scala, sc |
| `csharp` | cs |
| `fsharp` | fs, fsi, fsx |
| `vbnet` | vb |
| `r` | r, rmd |
| `elixir` / `erlang` | ex, exs / erl, hrl |
| `haskell` / `ocaml` | hs, lhs / ml, mli |
| `clojure` | clj, cljs, cljc, edn |
| `verilog` / `vhdl` | v, sv / vhd, vhdl |
| `asm` | asm, s |
| `protobuf` / `graphql` | proto / graphql, gql |
| `hcl` | tf, tfvars |
| `dockerfile` / `makefile` / `cmake` | dockerfile / mk, make, mak / cmake |
| `nginx` / `apache` | nginx / apache, htaccess |
| `rst` / `asciidoc` | rst / adoc, asciidoc |
| `latex` / `bibtex` | tex, sty, cls / bib |
| `diff` | diff, patch |
| `markdown` | md, markdown, mdx |
| `text` | txt, text, log, csv, tsv, lock |

Quirks worth knowing (all from the source table): `.h` maps to `c`, not `cpp`; `.t` is Perl (not TypeScript); a file literally named `.env` gets `text` (special-name layer) while `foo.env` gets `bash` (extension layer); extensionless files with no special name get a bare fence with no tag.

## Sizes, tokens and counters

- **Human sizes** (`human_size`, verified): `< 1024` → `N B`; KiB with one decimal; MiB/GiB with two; rounding is half-away-from-zero — a 8699-byte tree reports `8.5 KiB` (a v4 fix that restored byte-parity with the PowerShell port).
- **Estimated tokens**: `ceil(bytes / 4)` per file, summed. Always an estimate — conservative for source code, under-estimating for CJK.
- **Counters**: `Candidates` = everything discovery enumerated; invariant `candidates = collected + skipped` is asserted at runtime (sort included) with a documented fallback. Definitions of every skip reason: [[Troubleshooting]].

## Divergences and deliberate omissions

Honest list — what the formats do **not** do:

1. **No syntax highlighting.** ctf emits *language tags* on fences; highlighting is the Markdown viewer's job. The document is a data structure, not a rendered page.
2. **Not an archive.** No compression, no random access, no per-file extraction API. It is one plain-text document. (The external field report ships `verify_ctf_output.py`, a third-party round-trip verifier/extractor, under `docs/field-report-2026-10-14/code/`.)
3. **JSON content is lossy for non-text bytes by design**: C0 control characters except `\t \n \r` are removed. Binary files are skipped upstream anyway, but a "text" file containing stray control bytes loses them in JSON (Markdown/txt keep whatever passed binary detection verbatim).
4. **`--toc` is Markdown-only**; JSON/JSONL/txt ignore it.
5. **txt has no anchors or heading semantics** — separators are plain `=====` lines.
6. **UTF-16 sources never appear** in any format (classified binary — NUL bytes); transcode with `iconv` first.
7. **The Markdown summary table shows raw hyphenated skip reasons** (`too-large`) while `--stats` sanitises them to underscores (`skip_too_large`) — both verified; scripts should not assume one spelling in both places.

---

## See also

- [[Options Reference]] — every flag that shapes these formats
- [[Token Budgets and LLM Context]] — the budget algorithm with worked numbers
- [[Reproducibility and CI]] — byte-identical output for committable snapshots
- [[Filtering and Selection]] — controlling what enters the document
- [[Windows Guide]] — byte-parity of the PowerShell port's output
