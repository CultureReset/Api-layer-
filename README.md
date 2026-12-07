# Api-layer-

**What it is:** a small Node.js/Express REST API for Gulf Coast Radar (GCR), sitting on top of the "launch gcr" Supabase project.
**What it does:** it serves business ("entity") listings and detail pages, takes public booking requests and song requests, and lets a business install or configure "tools" (the app-store idea).
**Status:** early prototype. Two code commits on 2026-07-30, then only README edits. The routes are complete enough to run, but the business-facing endpoints have no auth. The previous README said the API was replaced by `gcr-api-clean` and that nothing calls this one. That is not verifiable from this repo.

## Where it fits

This is the back end for **Gulf Coast Radar**, the public visitor guide in A NEXT GENT. It reads and writes the GCR Supabase tables (`entity`, `entity_*`, `section_*`, `bookings`, `artists`, `song_requests`, `entity_tools`). It has no link to Ghost, approvals, Paperclip or the SMS path. A comment in `routes/bookings.js` names `gcr-api-clean` as the pattern for admin session checks.

## How it works

1. `server.js` loads `.env` (dotenv), sets up CORS from `CORS_ORIGIN` (a comma list; if it's empty, all origins are allowed) and JSON body parsing. It mounts `/api/health` and `/api/entities`, then a 404 handler and an error handler (`middleware/errorHandler.js`). It listens on `PORT` (default 3001).
2. `config/db.js` builds one Supabase client from `GCR_SUPABASE_URL` and `GCR_SUPABASE_SERVICE_KEY`. It uses the service-role key, which bypasses RLS. If either variable is missing, the process exits.
3. `routes/health.js`: `GET /api/health` does a head count on `entity` and returns `{status:'ok', database:'launch gcr'}`.
4. `routes/entities.js`:
   - `GET /api/entities` returns a paged list (`page`, `limit` ≤100). It has filters `type`, `subtype`, `city`, `search` and `includeInactive`, and sorts by `sort_order`, then `name`.
   - `GET /api/entities/:slug` returns the entity row and, in parallel, its hours, photos, tags, features, perfect-for, active events, active specials, visible sections and enabled tools.
   - Section content is filled in by `utils/sections.js` (`attachSectionContent`). It maps `section_type` to a table: `section_rich_text`, `section_bullets`, `section_groups` (plus `section_items` per group), `section_items`, `section_cards`, `section_photos`, `section_hours` and `section_location`.
5. Nested routers (they resolve `:slug` through `utils/lookupEntity.js` → `findEntityBySlug`):
   - `routes/bookings.js`: `POST /:slug/bookings` inserts a `bookings` row with status `pending` (it needs `customer_name`). `GET` lists the entity's bookings.
   - `routes/song-requests.js`: `POST /:slug/song-requests` finds or creates a default `artists` row for the entity, then inserts into `song_requests` (it needs `song_name`; optional tip fields). `GET` returns the queue.
   - `routes/tools.js`: `GET /:slug/tools` lists all installed tools. `PUT /:slug/tools/:toolKey` upserts into `entity_tools` (on conflict `entity_id,tool_key`).
6. `utils/asyncHandler.js` wraps async handlers so that errors reach the error middleware.

## What's inside

| Path | Contents |
|---|---|
| `server.js` | Express entry point, CORS, route mounting, listen |
| `config/db.js` | Supabase client (service role) |
| `routes/health.js` | `GET /api/health` |
| `routes/entities.js` | Entity list/detail; mounts the bookings, song-requests and tools routers |
| `routes/bookings.js` | Booking request create/list |
| `routes/song-requests.js` | Song request create/list, auto-creates an `artists` row |
| `routes/tools.js` | App-store tool list/upsert per entity |
| `middleware/errorHandler.js` | 404 and JSON error responses |
| `utils/` | `asyncHandler.js`, `lookupEntity.js` (slug → id), `sections.js` (section content loader) |
| `.env.example` | Env var template |
| `package.json` | Scripts `start`, `dev`; deps express, cors, dotenv, @supabase/supabase-js; Node ≥18 |

There are no tests, no Dockerfile and no SQL/migrations. The schema lives in the Supabase project, not in this repo.

## Run / deploy

```bash
cp .env.example .env   # fill in values
npm install
npm run dev            # node --watch server.js
npm start              # node server.js
```

Port: `PORT` (default 3001).
Config (names only): `GCR_SUPABASE_URL`, `GCR_SUPABASE_SERVICE_KEY`, `PORT`, `NODE_ENV`, `CORS_ORIGIN`.
There is no deploy config in the repo.

## Last month

Since 2026-11-07 there have been only two commits, both on 2026-11-11, and both are README rewrites ("docs: add a clear README…"). The code hasn't changed since 2026-07-30.

Other branches: `claude/linux-build-cleanup-dfpu0e` (2026-09-15) and `claude/repo-code-analysis-y4n1k7` (2026-09-30). Each one changes only `README.md`.

## Gaps and risks

- **No auth** on `GET /bookings`, `GET /song-requests`, `GET /tools` or `PUT /tools/:toolKey`. Anyone can list customer bookings (names, emails, phones) or change a business's tools. The code comments say this must be locked down before going public.
- It uses the Supabase **service-role key** for everything, including public POSTs, so RLS gives no protection.
- No input validation beyond the one required field. `search` is passed into an `ilike` pattern as is.
- If `CORS_ORIGIN` is unset, CORS allows any origin.
- It may be duplicated by `gcr-api-clean` (per the earlier README).
- Secrets: none committed. `.env.example` holds a real Supabase project URL (`GCR_SUPABASE_URL`) but only a placeholder key.
