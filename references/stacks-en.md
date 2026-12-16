# POLO — Stack Rules (EN)

Project formatter and linter configs always outrank these rules. Keep comments at zero by default — allow one on a non-trivial block only for *why*, a platform quirk, or resource ownership, and delete anything that restates the next line.

## Python

- `snake_case` for functions and variables, `PascalCase` for classes; group imports matching the project: stdlib, third-party, local
- Type hints only where the project already uses them; do not annotate a script that never had them
- `pathlib` over `os.path`, f-strings, context managers; pass `encoding="utf-8"` for text I/O and stream large files instead of reading everything into RAM
- Follow Ruff, Black, mypy, or pyright from the start rather than planning to format later
- Docstrings only for complex public functions or when the project requires them; catch specific exceptions and use bare `except` only deliberately with the reason beside it
- Do not add classes or dataclasses just to hold ten lines of logic

## C++

- Project toolchain decides everything: MSVC/Clang/GCC, `.clang-format`, naming style; do not impose your own casing
- RAII everywhere; raw `new`/`delete` only when the project already uses them and ownership is obvious. Smart pointers, `const&` for non-trivial read-only params (by value for cheap trivial types), `std::move` only where ownership transfers and never on return values blocking NRVO
- `#pragma once` or include guards — whatever the project uses; keep includes in the same order as neighbors
- Prefer non-owning views such as `std::string_view` when the standard allows and lifetimes stay obvious; watch signed/unsigned conversions
- Comments only for WinAPI/OS quirks, ownership, threads, and synchronization; extract magic numbers into named constants only when reused or non-obvious

## TypeScript

- Follow the project's `tsconfig`; under `strict`, avoid `any` — use `unknown` and narrow it, and avoid blind `as` casts on external or untrusted data
- `const` by default, `let` only on reassignment; match project import conventions (ESM/CJS, path aliases, file extensions)
- Keep types next to usage; do not create a global types file for a single feature
- React/UI: `PascalCase` components, follow the project's hook style, type props nearby
- Follow the project's Prettier, ESLint, or Biome config; keep comments rare — let the types speak

## Go

- `gofmt` is mandatory; use short idiomatic names (`ctx`, `err`, `req`, `cfg`)
- Wrap errors with `fmt.Errorf("...: %w", err)`; never swallow errors silently and do not invent custom error types without a reason
- Keep interfaces small and declared by the consumer, not the producer
- Pass `context.Context` first for I/O or cancellable work; `defer` cleanup and check close errors on writes
- Doc comments on exported items only when the project or linter requires them, plus comments for non-obvious decisions; use table-driven tests when that is the project style

## PowerShell

- Scripts: approved `Verb-Noun` names, singular nouns, `[CmdletBinding()]`, typed parameters
- Full command names with no aliases in shared scripts; pass objects through the pipeline instead of parsing text output
- Match the project's `$ErrorActionPreference` and error handling; use `-ErrorAction Stop` inside `try`/`catch` when catching cmdlet failures
- Use `-LiteralPath` wherever wildcards are possible; note PS 5.1 vs 7+ differences when the repo mixes them
- Comments only for tricky cases, destructive actions, or platform workarounds with the reason
