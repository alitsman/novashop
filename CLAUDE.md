# NovaShop

Web shop built as a test automation target. Three independent npm packages, no root package.json. Node >=24.

- `frontend/`: React 19, Redux Toolkit, React Router, Vite, TypeScript
- `backend/`: Express 5, PostgreSQL (`pg`), Zod, TypeScript; SQL migrations in `backend/migrations/`, seed data in `backend/seed-data/`
- `automation/`: Playwright tests (api, db, ui, hybrid, e2e), TypeScript
- `.github/workflows/`: CI; `docs/test-strategy.md`: test layers and merge gate

## Checks and tests

Run from inside the package folder.

- `npm run check` in `backend/` and `frontend/`: lint, format check, build
- `npm run check` in `automation/`: typecheck, lint, format check, test tag check
- `npm run test:ui` in `automation/`: isolated UI tests, no database needed
- `npm run test:integrated` in `automation/`: API, DB, Hybrid and E2E tests; resets the test database first
- Docker alternative: see "Run the tests in Docker" in README.md

## Test database

Automated tests and test setup use only novashop_test. Never run migrations, seeds or database resets against any other database as part of testing.

- Use `npm run migrate:test`, `seed:test` and `db:reset:test` in `backend/`. Never use the plain `migrate` or `seed` scripts for tests.
- `backend/src/db/testDatabaseGuard.ts` refuses any other database name.
- Local connection string: `.env.test` in the repo root (see README.md, "Run the tests with Node.js").

## Working rules

- Work in a separate branch named `NOVA-123-short-description` (Jira key first).
- PR title: `NOVA-123: short description`.
- Before opening a PR, run `npm run check` in every changed package, plus the tests that cover the change.
- Do not change app code only to make a test pass. If a test fails, find out whether the test or the app is wrong, and report app bugs.
- Change seed data (`backend/seed-data/`, `backend/src/db/seed.ts`) only when the task explicitly requires it, never to make a test pass.
- Do only what was asked. Suggest extra work, don't do it.

## Jira

The Jira process rules live in the project skills (for example `/analyze-epic`). Work in Jira only through them.

- Never delete Jira issues.
- Never edit the description or fields of an existing Epic or Story. Suggest changes in a comment.
- Change an issue's status only when a project skill tells you to. Never move an issue into a status that only a human may set.

## Approvals

- Never approve your own work. Only a human approves requirements, plans, task breakdowns, PRs and final results.
- A readiness check run by a project skill (for example "Readiness check passed") is not an approval. It only confirms that what the human approved is complete and unchanged.

## Never

- Turn off or weaken checks (lint, format, typecheck, tag check, the test database guard).
- Add retries to the merge gate. Pull requests run with `--retries=0` on purpose.
- Edit anything in `.github/`.
- Read `.env` files.
- Import app source code or backend schemas into `automation/`. Tests check the API as an outside client.

## How to report

- Say which files you actually read. Don't present search results as files you read.
- Separate verified facts from assumptions.
