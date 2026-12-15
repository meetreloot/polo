# POLO — Stack Rules (EN)

Universal rule: the project's formatter and linter configs always outrank these guidelines. Keep comments scarce — zero by default. One comment is allowed on a non-trivial block, only about "why this way", a platform quirk, or resource ownership. Delete any comment that restates the next line of code. Names should tell the story themselves, which makes comments unnecessary.

## Python

- `snake_case` for functions and variables, `PascalCase` for classes; group imports the way the project does: standard library, third-party, local
- Type hints only where the project already uses them; do not plaster annotations across a script that never had them
- `pathlib` instead of `os.path`, f-strings, context managers for files and connections
- If the project uses Black, Ruff, or mypy, write to satisfy them immediately instead of planning to "format later"
- Docstrings only for complex public functions, or when the project already uses them. Catch specific exceptions; use a bare `except` only deliberately, with the reason next to it
- Do not grow classes and dataclasses just to hold ten lines of logic

## C++

- The project stack decides everything: MSVC or another compiler, `.clang-format`, naming style. Do not impose your own `PascalCase`/`camelCase` on a project that lives otherwise
- RAII everywhere; raw `new`/`delete` only when the project already works that way and ownership is obvious. Smart pointers, `const&` for input parameters, `std::move` only where moving is genuinely needed
- `#pragma once` or include guards — whatever the project uses. Includes in the same order as neighboring files
- Comments only about WinAPI quirks, memory ownership, threads, and synchronization. Never comment the obvious or narrate the code
- Extract magic numbers into named constants only when they are reused or non-obvious

## TypeScript

- Live by the project's `tsconfig`. If it is `strict`, do not smuggle in `any` instead of doing the type work; use `unknown` and narrow it when you need an exit
- `const` by default; `let` only where the value really changes. ESM imports the way the project does them
- Keep types next to their usage; do not invent a global types file for one feature
- React and similar: `PascalCase` components, hooks the way the project writes them, props typed at the call site
- Comments are almost always redundant: the type already said it. The project's Prettier/ESLint config is law

## Go

- `gofmt` is mandatory; never argue with it. Short idiomatic names: `ctx`, `err`, `req`, `cfg`
- Wrap errors with `fmt.Errorf("...: %w", err)`; do not swallow them silently and do not invent error types without a reason
- Interfaces stay small and are declared by the consumer, not the producer
- Comments only as doc comments on exported items when the project linter requires them, and for non-obvious decisions. Table-driven tests when that is the project style

## PowerShell

- Scripts: approved `Verb-Noun` names, singular nouns, `[CmdletBinding()]`, typed parameters
- Full command names, no aliases in code that other people will read. Pipeline objects instead of parsing command output as text
- `$ErrorActionPreference` and error handling the way the project already does them; do not invent a house style
- Use `-LiteralPath` for paths wherever wildcards are possible. A comment only for a tricky case, a destructive action, or a platform workaround with its reason
