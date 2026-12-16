# POLO — Go Rules (EN)

`gofmt` and project linter configs always outrank these rules. Comments stay minimal — doc comments on exported symbols only when the project or linter expects them, plus brief notes for non-obvious invariants.

- **Idioms:** `gofmt` is law. Short idiomatic names (`ctx`, `err`, `req`, `cfg`), small interfaces declared at the consumer, not the producer.
- **Errors:** wrap with `fmt.Errorf("doing X: %w", err)`; match with `errors.Is` / `errors.As`. Never swallow errors silently (`_ = err` only intentionally with the reason) and do not invent custom error types without need.
- **Context & resources:** pass `context.Context` first for I/O or cancellable work; `defer` closes and check `Close()` errors on writable resources.
- **Concurrency:** always define who closes a channel and how goroutines exit (avoid leaks on cancelled `ctx`); run `go test -race ./...` when touching shared state or goroutines.
- **Tests:** table-driven tests when the repo uses them; avoid heavy mocking frameworks where a small consumer interface works.
