# ctf — Collect To File: Wiki

<img src="https://img.shields.io/badge/version-4.1.0-brightgreen" alt="version 4.1.0"> <img src="https://img.shields.io/badge/bash-4.2%2B-blue" alt="bash 4.2+"> <img src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS-lightgrey" alt="Linux / macOS"> <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6" alt="Windows 10/11"> <img src="https://img.shields.io/badge/license-MIT-yellow" alt="MIT">

`ctf` recursively collects the source files of a directory tree into **one document** — Markdown, JSON, JSONL or plain text — preserving paths relative to the source root. It is built for assembling LLM context (with an estimated token budget), reading cross-file changes as a single review packet, and producing reproducible, hash-annotated source snapshots for audits. One self-contained script per platform (bash 4.2+; PowerShell 5.1+ on Windows), no dependencies, no build step — and every rejection is reported by reason, so a missing file is never a mystery.

This wiki documents v4.1.0 at commit `c251daf`. Every claim here is either traced to a source line or reproduced by executing the tool (a 147-check probe battery plus the project's own test suite); measured divergences from the README are called out explicitly rather than smoothed over.

## Contents

- [Quick start](#quick-start)
- [Key features](#key-features)
- [Wiki map](#wiki-map)
  - [Overview](#overview)
  - [Install](#install)
  - [Usage](#usage)
  - [Operating](#operating)
  - [Reference](#reference)
- [About this documentation](#about-this-documentation)
- [See also](#see-also)

---

## Quick start

Five minutes, any platform:

```bash
# Linux / macOS
git clone https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file && make install      # → ~/.local/bin/ctf
ctf --version                                # ctf v4.1.0
```

```powershell
# Windows (PowerShell 7.6+ for the installer)
git clone https://github.com/paulmann/ctf-collect-to-file.git
cd ctf-collect-to-file
pwsh -NoLogo -NoProfile -NonInteractive -File .\install-ctf.ps1
ctf --version                                 # in a NEW terminal
```

First documents:

```bash
ctf --git all -o context.md .                       # everything git tracks or would track
ctf -e py,js --token-budget 120000 -o llm.md .      # fit a context window
ctf --stats .                                       # what would be collected (writes nothing)
ctf --dry-run -e php . | head                       # per-file TSV preview
```

Full walkthrough with real output: [[Getting Started]].

## Key features

- **Four output formats** — Markdown with per-file fences, single-object JSON, streamable JSONL, grep-friendly text. Byte-identical across Linux/macOS/Windows (parity suite in CI).
- **Token budgeting** — `--token-budget N` with `ceil(bytes/4)` estimates, line-boundary truncation or whole-file drops, all counted in the summary.
- **Escape-proof fences** — the fence around each file is computed from that file's content (CommonMark closing rules), so no file can break the document.
- **Skip reasons as a contract** — 17 counted reasons (`binary`, `excluded-dir`, `too-large`, `duplicate`, `token-budget`, …); `candidates = collected + skipped` is asserted at runtime.
- **Reproducible output** — `--no-timestamp` / `SOURCE_DATE_EPOCH` make snapshots byte-identical, committable and diffable.
- **Git-aware enumeration** — `--git all` lets `.gitignore` do the filtering; 49+22 built-in excludes pruned before descent for everything else.
- **Safety by construction** — no `eval`, config files treated as data (whitelist + metacharacter rejection), hostile file names inert, atomic writes, symlink write-through, output never collected into itself.
- **Self-update with validation gates** — size/shebang/`bash -n`/version checks before install, timestamped backup, inode-preserving write, mirror support via `CTF_UPDATE_BASE_URL`.
- **Zero-install footprint** — one file; works from a curl-downloaded script; optional tools (`file`, `git`, `sha256sum`, `curl`) auto-detected and reported by `--print-config`.

## Wiki map

### Overview

| Page | What you get |
|:---|:---|
| [[Getting Started]] | Install → verify → first document, with real output explained |
| [[Features and Use Cases]] | Complete capability matrix, the three core scenarios, honest limitations |
| [[Design Philosophy]] | The 20 recorded design decisions (DR-01…DR-20) and the v3 defect audit that caused the v4 rewrite |

### Install

| Page | What you get |
|:---|:---|
| [[Installation and Deployment]] | All install paths, requirements matrix, pinned-version and air-gapped deployment |
| [[Configuration Reference]] | The 31 config variables, security rules, environment variables, `--print-config` |
| [[Options Reference]] | Every option: syntax, default, verified behaviour; exit codes; exact validation messages |

### Usage

| Page | What you get |
|:---|:---|
| [[Usage Guide]] | Task recipes: LLM context, review packets, audit snapshots, machine-readable pipelines |
| [[Output Formats]] | The four formats field by field, with real samples; rendering options; divergences |
| [[Filtering and Selection]] | Extensions, globs, default excludes (full lists), git modes, symlinks, skip reasons |
| [[Token Budgets and LLM Context]] | The estimate, the algorithm, worked examples, budget strategies |
| [[Windows Guide]] | Installer layout, the two measured launcher traps, option-name parity table |

### Operating

| Page | What you get |
|:---|:---|
| [[Self-Update Guide]] | Channels, transports, validation gates, rollback, mirrors, CI gate pattern |
| [[Security and Threat Model]] | Threat model, verified defences, residual risks, hardening checklist |
| [[Reproducibility and CI]] | Byte-identical snapshots, machine-readable interfaces, pipeline patterns |
| [[Performance and Batching]] | Why large trees stay fast; published and independently measured numbers; tuning |

### Reference

| Page | What you get |
|:---|:---|
| [[Architecture]] | Pipeline diagram, component map with line numbers, function index, the PowerShell port |
| [[Troubleshooting]] | Exit codes, skip-reason dictionary, every verbatim error message, Windows traps |
| [[FAQ]] | Short answers, including the name collision with Capture-The-Flag |
| [[Changelog and Versioning]] | Release history 1.0.0 → 4.1.0, versioning mechanics, v3→v4 migration |
| [[Glossary]] | Canonical vocabulary, one concept per term |

## About this documentation

Produced with a fact-verification pipeline: the subject was cloned at `c251daf`, inventoried, **executed** (its own 8-file test suite plus a custom 147-check probe battery covering formats, fences, binary determinism, budgets, config safety, the full self-update flow against a local HTTP server, hostile file names, symlinks, git modes and reproducibility), and only then documented. Where the README's claims and measured behaviour diverge — the config-file precedence quirk, symlink reporting in filesystem mode, `--update-force` as a pure modifier, stats-key sanitisation — the wiki documents the behaviour and says so. Known open defects of v4.1.0 (missing executable bit; three style-level shellcheck findings in the update path) are reported, not hidden.

Subject repository: [paulmann/ctf-collect-to-file](https://github.com/paulmann/ctf-collect-to-file) · License: MIT · Author: Mikhail Deynekin ([deynekin.com](https://deynekin.com))

---

## See also

- [[Getting Started]] — the natural next page
- [[Options Reference]] — the complete CLI surface
- [[Troubleshooting]] — when something looks wrong
- [[Security and Threat Model]] — for security-sensitive adoption decisions
