# POLO — Docker, Compose & CI Rules (EN)

Repository base images, registry rules, and workflow conventions always outrank these rules. Comments stay zero by default — allow one only for non-obvious build workarounds or pinned digest reasons.

- **Docker cache & size:** copy lockfiles/manifests and install deps *before* copying the rest of the repo; use multi-stage builds; pin specific base image tags/digests instead of floating `:latest`; keep a `.dockerignore` (`.git`, `node_modules`, `.venv`, `.env`, logs, build dirs).
- **Container runtime & secrets:** run as a non-root `USER`; never bake secrets into `ENV`/`ARG`/layers (use BuildKit `--mount=type=secret` or runtime env); use exec-form `CMD`/`ENTRYPOINT` (`["app", "--flag"]`) so `SIGTERM` reaches the process cleanly.
- **Compose:** define explicit `restart` policies, scope named volumes/bind mounts clearly, gate startup dependencies with `healthcheck` + `condition: service_healthy`, and avoid binding internal DB/cache ports on `0.0.0.0` unless explicitly needed.
- **CI (GitHub Actions, etc.):** match repo action pinning (prefer SHAs for third-party actions in sensitive repos); set least-privilege `permissions:`; cache package-manager stores; cancel stale PR runs with `concurrency:`; never interpolate untrusted PR text (`github.event.*`) directly inside `run:` scripts (pass via `env:`).
