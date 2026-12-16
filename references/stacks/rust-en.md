# POLO — Rust Rules (EN)

`rustfmt`, `clippy`, and `Cargo.toml` edition/MSRV settings always outrank these rules. Comments stay zero by default — allow one only for non-obvious invariants, doc comments required by lints, or `// SAFETY:` proofs.

- **Toolchain & idioms:** respect the pinned Rust edition and MSRV; accept `&str` / `&[T]` instead of `&String` / `&Vec<T>` in parameters. Use idiomatic iterators without turning simple loops into unreadable chains.
- **Ownership:** borrow before cloning — do not fight the borrow checker with pointless `.clone()` spam or `Rc<RefCell<...>>` when a clean borrow or index works.
- **Errors:** propagate with `Result` and `?`; follow the repo's error crate (`thiserror` for libs, `anyhow` for bins — do not add either unasked). Avoid `.unwrap()` / `.expect()` outside tests or proven invariants; if using `expect`, state *why* it cannot fail.
- **`unsafe` & async:** avoid `unsafe` unless required, and document the exact invariant in `// SAFETY:`. In async (`tokio`, etc.), never block executor threads with heavy sync I/O or CPU work, and never hold `std::sync::MutexGuard` across `.await`.
- **Verification:** prefer `cargo check`, `cargo clippy --all-targets`, and `cargo test` matching the workspace setup.
