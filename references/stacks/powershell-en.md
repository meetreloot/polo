# POLO — PowerShell Rules (EN)

Project formatter/PSScriptAnalyzer configs always outrank these rules. Comments stay zero by default — allow one only for tricky edge cases, destructive operations, or Windows/platform workarounds with the reason.

- **Structure:** approved `Verb-Noun` names, singular nouns, `[CmdletBinding()]`, typed `[Parameter(...)]` definitions.
- **Pipeline & clarity:** full cmdlet names, no aliases in shared scripts. Pass objects through the pipeline instead of regex-parsing formatted text output.
- **Errors & paths:** follow the project's `$ErrorActionPreference` / `try`/`catch` pattern; use `-ErrorAction Stop` inside `try`/`catch` when catching non-terminating cmdlet errors. Use `-LiteralPath` wherever wildcards can appear.
- **Safety & versions:** support `-WhatIf` (`SupportsShouldProcess`) on destructive actions when repo style expects it; watch PS 5.1 vs 7+ differences (encoding defaults, ternary/null-coalescing operators, `ForEach-Object -Parallel`).
