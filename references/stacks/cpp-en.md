# POLO — C++ Rules (EN)

Project compiler, `.clang-format`, and standard configs always outrank these rules. Comments stay zero by default — allow one on a non-trivial block only for OS/WinAPI quirks, ownership, threads, or synchronization.

- **Toolchain first:** MSVC/Clang/GCC, language standard, `.clang-format`, and naming style come from the repo — do not impose your own casing or features unavailable in the pinned standard.
- **Ownership & lifetime:** RAII everywhere; raw `new`/`delete` only when the project does and ownership is obvious. Smart pointers (`std::unique_ptr` by default), `const&` for non-trivial read-only params (by value for cheap trivial types), `std::move` only when transferring ownership and never on return values blocking NRVO.
- **Headers & views:** `#pragma once` or include guards matching neighbors, same include order. Prefer `std::string_view` / `std::span` when the standard allows and lifetime is obvious; watch dangling views of temporaries and signed/unsigned mismatches.
- **Concurrency & WinAPI:** guard shared state consistently, avoid holding locks across callbacks/I/O, check return values/error codes (`GetLastError()` immediately after WinAPI calls before anything overwrites it).
- **Constants & hygiene:** extract magic numbers into named constants only when reused or non-obvious; compile with project warnings clean.
