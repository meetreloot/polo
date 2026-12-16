# POLO — Bash / Shell Rules (EN)

Repository shell style and `shellcheck` configs always outrank these rules. Comments stay zero by default — allow one only for non-obvious POSIX quirks, traps, or destructive steps.

- **Safety header:** for standalone scripts, start with `#!/usr/bin/env bash` and `set -euo pipefail` (verify callers expect it; `set -e` has sharp edges in conditionals and functions).
- **Quoting & arrays:** double-quote every expansion (`"$var"`, `"${arr[@]}"`); never parse `ls` output. Use arrays instead of space-joined command strings; use `printf` instead of `echo` for arbitrary data.
- **Portability & cleanup:** prefer `[[ ... ]]` only under Bash (use `[ ... ]` under `#!/bin/sh`). Clean up temp files with `mktemp` + `trap`, and run `shellcheck` if available.
- **Common traps:** pass `--` before filenames from variables so leading `-` never acts as a flag; check exit codes explicitly instead of chaining unchecked `cd`.
