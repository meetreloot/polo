# POLO — Python Rules (EN)

Project formatter, linter, and type-checker configs always outrank these rules. Comments stay zero by default — allow one on a non-trivial block only for *why*, a platform quirk, or resource ownership.

- **Style & structure:** `snake_case` functions/variables, `PascalCase` classes; import order matching Ruff/isort (stdlib, third-party, local). Do not wrap ten lines of logic in a class or dataclass.
- **Types:** add type hints only where the project already uses them; do not annotate scripts that never had them. Match Ruff, Black, mypy, or pyright from the start.
- **I/O & errors:** prefer `pathlib` over `os.path`, f-strings, context managers, and explicit `encoding="utf-8"`. Stream large files line by line instead of `read_text()`. Catch specific exceptions; bare `except` only deliberately with the reason beside it.
- **Common traps:** never use mutable default arguments (`def f(x=[])`); use `subprocess.run(..., check=True, shell=False)` with list args; always set `timeout=` on HTTP/network calls.
- **Testing & AI-slop traps:** use `pytest` fixtures/parametrize when the repo does. Avoid `from x import *`, useless docstrings on trivial helpers, and swallowing `KeyboardInterrupt`.
