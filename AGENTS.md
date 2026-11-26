# Project guide

## Commands
- Install: `npm install`
- Test: `npm test` (single file: `npx vitest path/to/file.test.js`)
- Lint: `npm run lint`
- Type check: `npx tsc --noEmit`
- Dev server: `npm run dev`

## Conventions
- ES modules (`import`/`export`), no CommonJS.
- Prefer `async/await` over promise chains.
- Use named exports; avoid default exports.
- Tests live next to source files as `*.test.js`.
- Follow the existing patterns in `src/` before inventing new ones.

## Structure
- `src/` application code
- `src/utils/` shared helpers (check here before writing a new one)
- `tests/` integration tests

## Rules
- Run lint and tests after making changes, and fix failures before finishing.
- Don't add new dependencies without asking.
- Don't modify or delete existing tests to make them pass.
- Never touch `.env` files or commit secrets.