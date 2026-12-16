# POLO — SQL Rules (EN)

Match the repo's SQL dialect (PostgreSQL, MySQL, SQLite, MSSQL) and migration tooling first. Comments stay zero by default — allow one only for index/lock quirks or intentional denormalization.

- **Safety:** parameterize every value (`$1`, `?`, `%s`, `:name`) — never interpolate user input into SQL text.
- **Precision:** list explicit columns instead of `SELECT *` in application queries; watch `NULL` semantics (`IS NULL`, `COALESCE`, `NOT IN` trap with nulls).
- **Performance & correctness:** check indexes and join cardinality on hot queries; avoid wrapping indexed columns in functions inside `WHERE` when a range predicate works; pair `LIMIT` with deterministic `ORDER BY` for pagination.
- **Migrations & transactions:** wrap multi-step writes in transactions; keep schema migrations small, reversible where possible, and explicit about locks and defaults on large tables.
