---
paths:
  - "**/*.{ts,tsx}"
---

# TypeScript

Applies to every `.ts` and `.tsx` file.

- `strict` mode stays on. Do not loosen `tsconfig` to make an error go away.
- No `any`, no non-null assertions (`!`), no `@ts-ignore`. Use `unknown` and narrow it.
- Validate external data where it enters the app (request bodies, API responses,
  env vars, storage) with `zod`; trust the inferred types after that point.
- Export types for shared shapes; do not redeclare the same shape twice.
