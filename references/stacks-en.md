# POLO — Stack Rules (EN)

Project formatter, linter, and compiler configs always outrank these rules. Keep comments at zero by default — allow one on a non-trivial block only for *why*, a platform quirk, or resource ownership, and delete anything that restates the next line.

## Python

- **Style & structure:** `snake_case` functions/variables, `PascalCase` classes; import order matching Ruff/isort (stdlib, third-party, local). Do not wrap ten lines of logic in a class or dataclass.
- **Types:** add type hints only where the project already uses them; do not annotate scripts that never had them. Match Ruff, Black, mypy, or pyright from the start.
- **I/O & errors:** prefer `pathlib` over `os.path`, f-strings, context managers, and explicit `encoding="utf-8"`. Stream large files line by line instead of `read_text()`. Catch specific exceptions; bare `except` only deliberately with the reason beside it.
- **Common traps:** never use mutable default arguments (`def f(x=[])`); use `subprocess.run(..., check=True, shell=False)` with list args; always set `timeout=` on HTTP/network calls.
- **Testing & AI-slop traps:** use `pytest` fixtures/parametrize when the repo does. Avoid `from x import *`, useless docstrings on trivial helpers, and swallowing `KeyboardInterrupt`.

## C++

- **Toolchain first:** MSVC/Clang/GCC, language standard, `.clang-format`, and naming style come from the repo — do not impose your own casing or features unavailable in the pinned standard.
- **Ownership & lifetime:** RAII everywhere; raw `new`/`delete` only when the project does and ownership is obvious. Smart pointers (`std::unique_ptr` by default), `const&` for non-trivial read-only params (by value for cheap trivial types), `std::move` only when transferring ownership and never on return values blocking NRVO.
- **Headers & views:** `#pragma once` or include guards matching neighbors, same include order. Prefer `std::string_view` / `std::span` when the standard allows and lifetime is obvious; watch dangling views of temporaries and signed/unsigned mismatches.
- **Concurrency & WinAPI:** guard shared state consistently, avoid holding locks across callbacks/I/O, check return values/error codes (`GetLastError()` immediately after WinAPI calls before anything overwrites it).
- **Comments & constants:** comments only for OS/WinAPI quirks, ownership, threads, and synchronization; named constants only when reused or non-obvious.

## TypeScript

- **Strictness:** live by `tsconfig`. Under `strict`, never sneak in `any` — use `unknown` and narrow it. Do not trust blind `as Foo` casts on external JSON, env vars, or API payloads; validate at the boundary.
- **Syntax & modules:** `const` by default, `let` only on reassignment. Match project module conventions (ESM/CJS, path aliases, explicit `.js` extensions under `NodeNext`).
- **Types & React:** keep types close to usage — no global `types.ts` dumping ground for a single feature. React/UI: `PascalCase` components, follow project hook patterns, type props inline or nearby, avoid unnecessary `useEffect` for derived state.
- **Async & safety:** handle rejected promises and pass `AbortSignal` / timeouts for fetches; never leave floating promises in async paths.
- **Tooling & AI-slop traps:** follow Prettier, ESLint, or Biome config; skip comments that just repeat the type signature, and avoid non-null assertions (`!`) unless proven right above.

## Go

- **Idioms:** `gofmt` is law. Short idiomatic names (`ctx`, `err`, `req`, `cfg`), small interfaces declared at the consumer, not the producer.
- **Errors:** wrap with `fmt.Errorf("doing X: %w", err)`; match with `errors.Is` / `errors.As`. Never swallow errors silently (`_ = err` only intentionally with the reason) and do not invent custom error types without need.
- **Context & resources:** pass `context.Context` first for I/O or cancellable work; `defer` closes and check `Close()` errors on writable resources.
- **Concurrency:** always define who closes a channel and how goroutines exit (avoid leaks on cancelled `ctx`); run `go test -race ./...` when touching shared state or goroutines.
- **Tests & comments:** table-driven tests when the repo uses them. Doc comments on exported symbols only when the project or linter expects them, plus brief comments for non-obvious invariants.

## PowerShell

- **Structure:** approved `Verb-Noun` names, singular nouns, `[CmdletBinding()]`, typed `[Parameter(...)]` definitions.
- **Pipeline & clarity:** full cmdlet names, no aliases in shared scripts. Pass objects through the pipeline instead of regex-parsing formatted text output.
- **Errors & paths:** follow the project's `$ErrorActionPreference` / `try`/`catch` pattern; use `-ErrorAction Stop` inside `try`/`catch` when catching non-terminating cmdlet errors. Use `-LiteralPath` wherever wildcards can appear.
- **Safety & versions:** support `-WhatIf` (`SupportsShouldProcess`) on destructive actions when repo style expects it; watch PS 5.1 vs 7+ differences (encoding defaults, ternary/null-coalescing operators, `ForEach-Object -Parallel`).
- **Comments:** only for tricky edge cases, destructive operations, or Windows/platform workarounds with the reason.

## Bash / Shell

- **Safety header:** for standalone scripts, start with `#!/usr/bin/env bash` and `set -euo pipefail` (verify callers expect it; `set -e` has sharp edges in conditionals/functions).
- **Quoting & arrays:** double-quote every expansion (`"$var"`, `"${arr[@]}"`); never parse `ls` output. Use arrays instead of space-joined command strings; use `printf` instead of `echo` for arbitrary data.
- **Portability & cleanup:** prefer `[[ ... ]]` only under Bash (use `[ ... ]` under `#!/bin/sh`). Clean up temp files with `mktemp` + `trap`, and run `shellcheck` if available.
- **Common traps:** pass `--` before filenames starting with variables when flags could sneak in; check exit codes explicitly instead of chaining unchecked `cd`.

## SQL

- **Safety:** parameterize every value (`$1`, `?`, `%s`, `:name`) — never interpolate user input into SQL text.
- **Precision:** list explicit columns instead of `SELECT *` in application queries; watch `NULL` semantics (`IS NULL`, `COALESCE`, `NOT IN` trap with nulls).
- **Performance & correctness:** check indexes/join cardinality on hot queries; avoid wrapping indexed columns in functions inside `WHERE` when a range predicate works; put `LIMIT` + deterministic `ORDER BY` on paginated queries.
- **Migrations & transactions:** wrap multi-step writes in transactions; keep schema migrations small, reversible where possible, and explicit about locks/defaults on large tables.
