# CRUSH.md

Build/lint/test
- Prereq: Node 18+, pnpm
- Install: pnpm install
- Build: pnpm build
- Lint/format: pnpm lint | pnpm format
- Typecheck: pnpm typecheck
- Dev: pnpm dev (if provided)
- Test: pnpm test | watch: pnpm test:watch
- Single test: pnpm vitest run tests/<file>.test.ts -t "name"

Code style
- Imports: ESM; order builtin, external, internal, relative; tsconfig paths if set
- Style: Prettier; 2-space, semicolons, trailing commas
- Types: strict; explicit public returns; avoid any; narrow unknown
- Naming: camelCase, PascalCase, UPPER_SNAKE; files kebab-case
- Errors/async: map provider errors; throw with cause or typed Result; no floating promises
- Testing: mock upstream providers; snapshot only for stable outputs
- Cursor/Copilot: none upstream; keep ≤30 lines
