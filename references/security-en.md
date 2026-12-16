# POLO — Security Review Checklist (EN)

Run through this on code reviews, endpoints, file handlers, auth flows, and subprocess/query code. Tie every finding to a real trust boundary and exploit path — skip theoretical noise in pure offline scripts.

- **Injection:** parameterize every SQL query (`$1`, `?`, `%s`, `:name`); use `subprocess.run(..., shell=False)` with list args (or `exec.Command` without `sh -c`); never interpolate untrusted input into shell commands, templates (SSTI), LDAP, or eval/exec.
- **Auth & access control:** verify authorization on every object ID (IDOR), not just authentication; reject hardcoded/default credentials; check JWT signature and pin allowed algorithms (never trust `alg: none` or unverified `decode`).
- **Secrets & logging:** never hardcode keys/tokens or commit `.env`; never log auth headers, cookies, passwords, or raw payment/PII payloads; do not leak full stack traces or SQL errors to external clients.
- **Paths & files:** resolve and verify user-supplied paths stay inside the intended base directory (`../` traversal, symlink escapes, zip-slip on archive extraction); cap upload sizes; use secure temp creation (`mktemp`, `tempfile`).
- **SSRF & outbound I/O:** validate/allowlist user-controlled URLs and block loopback/private/cloud-metadata ranges (`169.254.169.254`); keep TLS certificate verification enabled; set explicit timeouts, size limits, and redirect caps.
- **Deserialization & parsing:** avoid `pickle`, `yaml.load` (use `safe_load`), unsafe XML (XXE — disable entities/DTD), and `eval`/`Function`; watch catastrophic regex backtracking (ReDoS) on untrusted strings.
- **Web & browser:** escape/sanitize untrusted HTML (avoid raw HTML / `dangerouslySetInnerHTML`); protect cookie-auth state changes against CSRF; never combine `Access-Control-Allow-Origin: *` with credentials; set secure cookie flags (`HttpOnly`, `Secure`, `SameSite`).
- **Crypto & randomness:** hash passwords with Argon2/bcrypt/scrypt (never MD5/SHA-1/SHA-256 alone); generate tokens/nonces with a CSPRNG (`secrets`, `crypto.randomBytes`, `crypto/rand`), not `random`/`Math.random`; compare secrets in constant time.
