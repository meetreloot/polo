# POLO — TypeScript Rules (EN)

Project `tsconfig`, linter, and formatter configs always outrank these rules. Comments stay zero by default — let the types speak, and comment only non-obvious *why* or browser/runtime quirks.

- **Strictness:** live by `tsconfig`. Under `strict`, never sneak in `any` — use `unknown` and narrow it. Do not trust blind `as Foo` casts on external JSON, env vars, or API payloads; validate at the boundary.
- **Syntax & modules:** `const` by default, `let` only on reassignment. Match project module conventions (ESM/CJS, path aliases, explicit `.js` extensions under `NodeNext`).
- **Types & React:** keep types close to usage — no global `types.ts` dumping ground for a single feature. React/UI: `PascalCase` components, follow project hook patterns, type props inline or nearby, avoid unnecessary `useEffect` for derived state.
- **Async & safety:** handle rejected promises and pass `AbortSignal` / timeouts for fetches; never leave floating promises in async paths.
- **Tooling & AI-slop traps:** follow Prettier, ESLint, or Biome config; skip comments repeating the type signature, and avoid non-null assertions (`!`) unless proven right above.
