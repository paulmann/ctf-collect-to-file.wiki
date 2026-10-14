# Token Budgets and LLM Context

The flagship use case for `ctf`: assemble a context document that **provably fits** a model's window. `--token-budget N` caps the whole document at an estimated N tokens, taking files in `--sort` order and either truncating or dropping whatever does not fit. This page documents the estimate, the exact algorithm (verified line by line and by execution), and practical strategies for spending a budget well.

## Contents

- [The estimate](#the-estimate)
- [The algorithm](#the-algorithm)
- [Worked example (real output)](#worked-example-real-output)
- [truncate versus drop](#truncate-versus-drop)
- [Spending the budget well](#spending-the-budget-well)
- [Workflows](#workflows)
- [Interactions with other options](#interactions-with-other-options)
- [See also](#see-also)

---

## The estimate

```text
estimated tokens = ceil(bytes / 4)        per file, summed over the document
```

Computed as `(bytes + 3) / 4` in integer arithmetic (`ctf.sh:2011`). Design decision DR-20 is explicit about what this is and is not:

- It is **an estimate, everywhere labelled as one**: `Estimated tokens` in the summary, `est_tokens` in `--stats`, `~N est. tokens` in the final `[INFO]` line.
- No real tokenizer is invoked — that would be a dependency and a runtime cost, incompatible with the single-file, zero-dependency design (DR-01).
- For source code, 4 bytes per token is **conservative** (real density is usually lower), so a budget is more likely under-used than overflown.
- For CJK text the estimate **under**-counts tokens (CJK characters are ~3 bytes in UTF-8 but often ≥1 token each) — budget CJK-heavy trees with margin. DR-20 records this trade-off.

Check any tree before committing to a budget:

```bash
ctf -e py --token-budget 120000 --stats .
# est_tokens=... is what the FULL selection would cost; compare with your budget
```

## The algorithm

Per file, in `--sort` order (`render`, `ctf.sh:2008-2032`):

```mermaid
flowchart TD
    A["Next file in sort order"] --> B["est = ceil(bytes / 4)"]
    B --> C{"est > budget_left?"}
    C -- no --> D["collect whole file<br/>budget_left -= est"]
    C -- yes --> E{"--budget-action?"}
    E -- "drop (or budget_left == 0)" --> F["skip: reason token-budget<br/>budget_dropped += 1"]
    E -- truncate --> G["allowed_bytes = budget_left × 4<br/>avg_line = file_bytes / file_lines<br/>keep_lines = allowed_bytes / avg_line (min 1)"]
    G --> H["collect keep_lines lines<br/>marker comment appended<br/>est = budget_left; budget_left = 0<br/>truncated_files += 1 if keep_lines < lines"]
```

Properties worth knowing (all verified):

- The **truncate cut lands on a line boundary** — `keep_lines` is derived from the file's average line length, never mid-line.
- A truncated file consumes exactly the remaining budget (`est` is set to `budget_left`), so the document total never exceeds `--token-budget`.
- Truncation is only *marked* when lines were actually cut: a one-line file that "does not fit" keeps its single line whole — no marker, no `truncated_files` increment (a subtle case our probe confirmed).
- Once `budget_left` reaches 0, every subsequent file is dropped regardless of `--budget-action` (there is nothing left to truncate into).
- The header/summary scaffolding itself is not budgeted — the estimate covers file content only.

## Worked example (real output)

Tree: `src/b.py` (22 bytes, 2 lines), `src/big.py` (31 bytes, 10 lines), `src/a.php` (17 bytes). Command:

```bash
ctf -e py --token-budget 5 --no-timestamp -o bud.md .
```

Arithmetic: `b.py` est = ceil(22/4) = 6 > 5 → truncate: allowed = 20 bytes, avg line = 11 → keep 1 line, budget_left → 0. `big.py` est = 8 > 0 → drop. `a.php` → skipped earlier (extension). Real document:

````markdown
# Project Source Code Aggregate

| Field | Value |
|:------|:------|
| Tool | ctf.sh v4.1.0 |
| Source | /tmp/of |
| Extensions | py |
| Candidates | 3 |
| Collected | 1 |

---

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

The same run with `--budget-action drop --stats`:

```text
candidates=3
collected=0
skipped=3
...
budget_dropped=2
skip_extension=1
skip_token_budget=2
```

## truncate versus drop

| | `--budget-action truncate` (default) | `--budget-action drop` |
|:---|:---|:---|
| File that does not fit | Cut at a line boundary, marked with `<!-- truncated to fit the token budget -->` | Skipped entirely, reason `token-budget` |
| Counters | `truncated_files` | `budget_dropped` |
| Best for | Maximising information density — every budget byte is used | Keeping files **whole or absent** — e.g. when a partial file would mislead the reader or the model |
| Boundary case | A single-line file keeps its whole line (nothing to mark) | Once `budget_left = 0`, everything after is dropped |

## Spending the budget well

The budget is spent in `--sort` order, so the sort decides **who gets in**:

```bash
# biggest-first: a few large files consume the window
ctf -e py --sort size --token-budget 120000 -o ctx.md .

# newest-first: the recently touched part of the codebase
ctf --git all --sort mtime --token-budget 120000 -o ctx.md .

# alphabetical (default): stable, predictable, directory-local
ctf --git all --token-budget 120000 -o ctx.md .
```

Combine with size caps so one generated monster cannot eat the window:

```bash
ctf -e py --max-size 64K --token-budget 120000 -o ctx.md .
```

Or pre-shrink per file with `--truncate-lines N` (applies to every file; the budget then tops up from many heads instead of a few whole files). `--dedup` returns budget spent on byte-identical duplicates.

## Workflows

**Will it fit?** — measure without writing:

```bash
ctf -e py --token-budget 120000 --stats . | grep est_tokens
```

**Straight into the clipboard** (stdout carries only the document; all `[INFO]` lines stay on stderr):

```bash
ctf -e py --token-budget 120000 -o - . | pbcopy     # macOS
ctf -e py --token-budget 120000 -o - . | xclip      # Linux (X11)
ctf -e py --token-budget 120000 -o - . | wl-copy    # Linux (Wayland)
```

**Review what made the cut** before sending it anywhere:

```bash
ctf -e py --token-budget 120000 --dry-run . | head -30   # TSV: path, lang, bytes, lines, sha12
```

**Iterate**: run with `--stats` at several budgets; the counters (`truncated_files`, `budget_dropped`) tell you whether you are cutting into files or losing them.

## Interactions with other options

| Option | Interaction |
|:---|:---|
| `--truncate-lines N` | Applied first as a hard per-file cap; the budget then works on the reduced file (the stricter limit wins per file) |
| `--line-numbers` | Number prefixes add bytes to the *rendered* content but the estimate uses **source file bytes** — budgets are computed pre-rendering (verified in `render`: `est` comes from `bytes`, the source size) |
| `--metadata` | Same: the HTML comment is scaffolding, not budgeted |
| `--dedup` | Duplicates are skipped before budget accounting — the budget never pays twice for identical bytes |
| `--sort` | Decides spending order (see above); `size`/`mtime` are descending |
| `--strict` | A budget of 0 with `drop` and everything too large → nothing collected → exit `4` |

---

## See also

- [[Output Formats]] — the truncation marker and summary counters in document context
- [[Options Reference]] — `--token-budget`, `--budget-action` syntax and validation
- [[Filtering and Selection]] — filters that run before the budget ever sees a file
- [[Usage Guide]] — end-to-end LLM-context recipes
- [[Design Philosophy]] — DR-20: why an estimate and not a tokenizer
