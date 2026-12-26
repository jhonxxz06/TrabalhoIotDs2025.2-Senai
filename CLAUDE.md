# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Clean Air is a multi-tenant IoT environmental monitoring platform (SENAI course project): ESP32/Arduino sensors publish JSON over MQTT, a Node/Express backend persists it to PostgreSQL and pushes it over Socket.IO to a React dashboard. Code comments, API messages, UI text and commit messages are in Portuguese (commits use `feat:`, `fix:`, `test:`, `ci:` prefixes).

Two independent npm projects, no root `package.json`: `backend/` and `frontend/teste-mcp/` (the real frontend, despite the name).

## Running locally (important)

`backend/.env` points to the **production** database. Never run `npm start`, `npm run dev` or `npm run seed` without overriding `DATABASE_URL`:

    DATABASE_URL="postgresql://<user>:<password>@localhost:5432/<local_db>" TELEGRAM_BOT_TOKEN="" npm start

Never read or print `.env` files.

## Commands

Backend (`cd backend`; needs PostgreSQL and a `.env`, see `.env.example`):

```bash
npm run dev                       # node --watch, port 3001
npm start
npm run seed                      # creates an admin user and its domain
npm test                          # Jest, all unit tests (DB and MQTT are mocked)
npm test -- mqtt.service          # one test file (path pattern)
npm test -- -t "name of test"     # tests matching a name
npm run test:coverage
node src/scripts/verify-migrations.js   # checks column types/tables on the configured DB
```

Frontend (`cd frontend/teste-mcp`):

```bash
npm start           # CRA dev server on port 3000
npm run build
npm test            # react-scripts test; there are currently no frontend tests
```

There is no lint script; ESLint runs only through CRA (`react-app` config) on the frontend. Swagger UI is served at `/api/docs`, generated from `@swagger` JSDoc blocks in the route files, so update them along with the routes.

## CI/CD

- CI (PRs to `main`, pushes to `cloud-database`): frontend build (Node 22), backend Jest, then boots the server and curls `/api/health` against a real database from secrets.
- CD: any push to `main` triggers a Render deploy of the backend.

## Backend architecture

`routes → middleware (authenticate, requireAdmin/requireRole, validate(zodSchema)) → controllers → models (raw SQL over pg) / services`.

**Schema and migrations** live entirely in `createTables()` in `config/database.js`, run on every boot. There is no migration tool: add new columns with `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` there. The `ADD CONSTRAINT IF NOT EXISTS` statements are not valid PostgreSQL and their errors are swallowed, so do not assume the `domain_id`/`admin_id` foreign keys exist.

**Multi-tenancy.** A "domain" is a tenant with a SaaS plan (`plans` table: user/device limits, overage tables, Telegram notifications). The JWT payload is not trusted for authorization: `req.user` carries only id/email/role, the RBAC middleware re-reads the role from the database, and each controller loads the user and compares `domain_id` with the resource's. Any new endpoint touching devices, widgets, data or users needs that same check; `subscribe:device` in `index.js` does it for Socket.IO.

**Models** return snake_case rows; `toPublic()`-style mappers convert to the camelCase the API and frontend use.

**MQTT pipeline** (`services/mqtt.service.js`): one client per device, opened at startup by `config/mqtt.js` and reopened by the device controller on create/update. Each message goes through DUP flag and 15s identical-payload dedup, Zod validation (`mqtt-payload.validator.js`), then in parallel: transactional insert into `mqtt_data` (per-device advisory lock, second dedup), `notificationService.check()`, and `mqtt:data` emitted to room `device:<id>`. Rejected payloads go to an in-memory buffer and emit `mqtt:validation_error`. `expected_fields` is read from the device but no such column exists, so in practice every payload value must be numeric.

**Notifications** (`services/notification.service.js`): min/max thresholds live in widget `config` (JSONB). Exceedances are counted in `exceedance_counters` and sent to Telegram (Empresarial plan only) once the count threshold is reached. Widgets are cached per device, so widget changes must call `refreshWidgetCache` / `resetCounters` as `widget.controller.js` does. The Telegram webhook is registered at boot only if `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET` and `BASE_URL` (or `RENDER_EXTERNAL_URL`) are set.

**Time** is displayed in `America/Sao_Paulo`: the pool sets the session time zone and data queries return preformatted `Data`/`Hora` columns used by the CSV export.

`index.js` forces IPv4 for outbound connections because of Render; keep it.

## Frontend architecture

No router and no state library. `App.js` holds session and domain state, switches pages through the `PAGES` constant, and passes data and handlers down as props (it also builds the CSV export). A new page means a `PAGES` entry, a `renderPage()` case and its navigation callbacks. Components follow `components/Name/{Name.js, Name.css, index.js}`.

All HTTP goes through `services/api.js` (fetch, token in `localStorage`) and the shared socket through `services/socket.js`. Both read `REACT_APP_API_URL`. Use `utils/logger.js` instead of `console.*` (silent in production); older code in `App.js` does not yet follow this.

## Tests

In `backend/src/__tests__/`: `unit/` mirrors `src/`, `helpers/` has entity factories and `req`/`res` mocks. Update `factories.js` when model fields change. `mqtt.service.js` keeps module-level Maps that are not reset between tests, so give each test a unique `deviceId`.

## Docs

`documentacoes/` holds deployment, user and maintenance manuals (PDF). The endpoint list in `README.md` is out of date (e.g. there is no `/api/admin/*`); trust `backend/src/routes/` and Swagger.
