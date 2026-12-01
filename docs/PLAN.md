# PLAN.md — DFUA sprint plan

Status marker: `▶ CURRENT` shows the active sprint. The build assistant moves it at sprint end, only
after the student approves. Roles: **[FE]** Frontend · **[BE]** Backend · **[QA]** Analytics & QA.

**Build order logic:** foundation → login → forms (admin side) → respondent side → event
capture → numbers from events → recommendations → charts → hardening. Each sprint ends in
something you can run and show, and each one needs only things built before it. The
dashboard comes late on purpose: it is only meaningful once real events exist.

| Sprint | Theme | Main requirement IDs |
|---|---|---|
| 0 ✅ | Foundation & scaffolding | NFR-5.1, NFR-5.2, FR-4.1 (schema) |
| 1 ✅ | Admin authentication | FR-8.1, NFR-3.1, NFR-3.3 |
| 2 ✅ | Form management API + Form Builder | FR-1.1–1.4, FR-8.2, NFR-4.1 |
| 3 ✅ | Respondent form-fill, sessions, submissions | FR-2.1–2.3, FR-4.1, NFR-1.1, NFR-4.2, NFR-7.1 |
| 4 ✅ | Event tracker + event ingest | FR-3.1–3.4, NFR-1.3, NFR-2.1, NFR-2.2, NFR-3.2, NFR-6.1 |
| 5 ✅ | Analytics engine | FR-5.1–5.3, NFR-1.2, NFR-5.1 |
| 6 ✅ | Recommendation engine | FR-7.1–7.2, NFR-5.1 |
| 7 ✅ | Dashboard UI | FR-6.1–6.2 |
| 8 ✅ | Hardening, QA, demo | FR-4.2, NFR-1.x, 2.x, 4.1, 5.2 + final traceability |

Rules that apply to every sprint are in the project rules file (§3) (start ritual, `explanation.md`
after each step, Definition of Done). Don't repeat them here; don't skip them.

---

## Sprint 0 — Foundation & scaffolding  ✅ DONE (approved 2026-11-16)
**Goal:** an empty-but-running skeleton that matches the architecture exactly.
**Why first:** every later sprint plugs into this structure; getting the layout, DB
schema, and tooling right now avoids rework.
**Branch:** `feature/project-scaffold`
**Open questions at start:** D-10 (test tooling). Ask for Node/MySQL versions installed
(target Node 20 LTS, MySQL 8). Confirm the docs were copied to `docs/source/`.

Tasks
- [x] [BE] `git init`; `.gitignore` (node_modules, `.env`, `server/uploads/`, build output); `.env.example` with `PORT`, `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `JWT_SECRET`, `JWT_EXPIRES_IN=8h`, `BCRYPT_ROUNDS=12`, `IP_HASH_SALT`, `EVENT_RETENTION_DAYS=180`, `CLIENT_ORIGIN`.
- [x] [BE] Create `server/` per SPEC §4: `app.js` (Express, JSON body, CORS for `CLIENT_ORIGIN`, mount `/api/v1`, central error handler), `server.js`, empty route/middleware/module files with a header comment naming their FR IDs, `GET /api/v1/health`.
- [x] [BE] `server/db/schema.sql`: all 8 tables + 5 indexes exactly as SPEC §5; `server/db/connection.js` (mysql2 pool from `.env`); a `npm run db:init` script that applies the schema.
- [x] [FE] `client/` with Vite + React + Tailwind; folder skeleton from SPEC §4 (`components/{FormBuilder,FormFill,Dashboard,Auth}`, `tracker/`, `api/`); react-router with placeholder routes: `/login`, `/admin/forms`, `/admin/forms/:id/edit`, `/admin/forms/:id/dashboard`, `/f/:shareLink`; Axios base instance pointed at `/api/v1` (Vite dev proxy).
- [x] [QA] Vitest set up in both packages; one smoke test each (health endpoint; a trivial client test). Root `README.md` with setup steps (install, create DB, `.env`, run).
- [x] [QA] Create the **Requirement → Where it lives** table in `explanation.md` (all 22 FR + 14 NFR, all "not yet built").

Acceptance
- [x] `npm run db:init` creates 8 tables + 5 indexes (verify with `SHOW TABLES`, `SHOW INDEX`).
- [x] `GET /api/v1/health` returns OK; client dev server loads and routes render placeholders.
- [x] Both test suites pass.
- [x] Fresh clone + README steps works. *(verified 2026-11-16)*
- [x] `explanation.md` has: Big Picture, Glossary (3-tier, REST, JWT, FK, SPA, …), Sprint 0 entries.

---

## Sprint 1 — Admin authentication  ✅ DONE (approved 2026-11-16)
**Goal:** an admin can register, log in, and reach protected pages; nobody else can.
**Why now:** FR-8.1/NFR-3.1 gate everything the admin does; building it before forms means
every later route is protected from day one.
**Branch:** `feature/admin-auth`

Tasks
- [x] [BE] `POST /auth/register` (validate email format + min password length, unique email, bcrypt cost 12 → `admins`), `POST /auth/login` (generic "invalid credentials" error; JWT payload `{adminId}`, 8 h expiry).
- [x] [BE] `middleware/auth.js`: verify `Bearer` JWT, inject `req.adminId`, 401 otherwise. Add a tiny protected `GET /auth/me` to prove it.
- [x] [FE] `components/Auth/`: login + register form; auth context keeps the JWT **in memory only**; Axios interceptor attaches the header; protected-route wrapper redirects to `/login`; logout.
- [x] [QA] Tests: register/login happy + failure paths; expired/garbage token → 401; password never appears in DB as plain text or in any response.

Acceptance
- [x] Register → login → `/admin/forms` placeholder opens; without login it redirects.
- [x] `SELECT password_hash FROM admins` shows a 60-char bcrypt hash.
- [x] Manually calling a protected endpoint with no/bad token returns 401.

---

## Sprint 2 — Form management API + Form Builder  ✅ DONE (2 manual checks still open: real-browser click-through, NFR-4.1 stopwatch; re-run in Sprint 8)
**Goal:** an admin builds a form with all five field types, saves, edits, publishes (gets
a share link), and unpublishes. Admins see only their own forms.
**Why now:** forms must exist before a respondent can fill one or any event can be recorded.
**Branch:** `feature/form-builder`
**Open questions at start:** D-8 (drag-drop approach). Preview D-1 (file-upload endpoint) —
decision needed by Sprint 3, but `middleware/upload.js` is built here.

Tasks
- [x] [BE] `routes/forms.js`: `GET /forms`, `POST /forms`, `GET /forms/:formId`, `PUT /forms/:formId`, `PATCH …/publish`, `PATCH …/unpublish`. Forms + fields saved in one transaction; `PUT` replaces the field list. Validate field type enum, labels, `validations` JSON shape (required, format, `maxFileSizeMB`, dropdown options).
- [x] [BE] Ownership middleware (`req.adminId` vs `forms.admin_id`) applied to every `:formId` route → 404/403 for others' forms (FR-8.2). Publish generates an unguessable `share_link` (e.g. 12+ char URL-safe random token) and returns the full URL; unpublish keeps the row but disables the link.
- [x] [BE] `middleware/upload.js`: Multer, disk storage in `server/uploads/`, size limit taken from the field's validation, rejects oversize with HTTP 400 (not wired to a route yet if D-1 not confirmed).
- [x] [FE] `components/FormBuilder/`: form list page (title, status, created, actions: edit / publish / unpublish / copy link / dashboard link); builder page: add field (5 types), edit label, required toggle, format rule (email/number), dropdown options, max file size, reorder (D-8), delete field, save draft, publish.
- [x] [FE] Design for **NFR-4.1**: plain labels, sensible defaults, publishing in ≤ 3 clicks after the last field is added, copyable link shown after publish.
- [x] [QA] Tests: CRUD, ownership (admin B cannot read/edit/publish admin A's form → blocked), unpublished form flagged, oversize upload → 400.

Acceptance
- [ ] Build a 5-field form in the UI, publish it, see the link; edit it; unpublish it. *(API + component tests done; your click-through pending)*
- [x] Second admin account cannot see or change the first admin's forms (UI **and** direct API call). *(direct API verified live: 404; list is per-admin)*
- [ ] Stopwatch demo: a non-technical person builds + publishes a basic form in < 10 min (record time in `explanation.md`; formal check in Sprint 8).

---

## Sprint 3 — Respondent form-fill, sessions, submissions  ✅ DONE
**Goal:** a respondent opens the public link, sees a privacy notice, fills the form with
live inline validation, and submits; everything is stored. (No tracking yet.)
**Why now:** the tracker in Sprint 4 attaches to a form that already works. Building the
plain form first isolates bugs: if tracking breaks later, we know the form itself is fine.
**Branch:** `feature/form-fill`
**Open questions at start:** **D-1** (upload endpoint), D-4 (who writes form_submitted),
D-11 (ip_hash salt).

Tasks
- [x] [BE] `GET /forms/:shareLink/public` (only `published`; unpublished/unknown → clean 404). Returns form + fields, no owner data.
- [x] [BE] `POST /sessions` `{form_id}` → creates `active` session with `ip_hash` (D-11); returns `session_id`.
- [x] [BE] `POST /forms/:formId/submit` `{session_id, responses[]}`: server re-validates every rule (never trust the client), rejects if form unpublished / session unknown / already submitted; in one transaction inserts `submissions` + `field_responses`, sets session `submitted` + `ended_at`, and (per D-4) inserts the `form_submitted` event.
- [x] [BE] File upload route per D-1 using `middleware/upload.js`.
- [x] [FE] `components/FormFill/`: public page at `/f/:shareLink`; visible `<label>` per input, `aria-describedby` error text, required markers; validation messages shown inline as the user types/blurs; submit disabled-state + success screen; **privacy notice banner** (NFR-7.1) shown before/with the form; responsive layout.
- [x] [QA] Tests: invalid email/number/required/oversize file rejected server-side; double-submit blocked; unpublished form unreachable; keyboard-only fill works.
- [x] [QA] Measure form render time on local network (NFR-1.1 target 2 s) and note it.

Acceptance
- [x] Open the share link in a private window (no login) → fill → submit → rows appear in `submissions` and `field_responses`. *(verified through the API/proxy; browser click-through still yours)*
- [x] Unpublish the form → the same link now shows "not available".
- [x] Privacy notice visible; errors are clear text, not colour-only.

---

## Sprint 4 — Event tracker + event ingest  ✅ DONE
**Goal:** every respondent interaction is captured, batched, delivered, and stored — without
slowing typing, and without losing events on a network drop.
**Why now:** it needs the working Form-Fill view (Sprint 3) to attach to, and it produces
the data every later sprint consumes.
**Branch:** `feature/event-tracker`
**Open questions at start:** D-5 (abandonment detection), D-9 (field_id), confirm event
semantics in SPEC §10.

Tasks
- [x] [FE] `tracker/eventTracker.js` — **no React imports.** API like `createTracker({formId, sessionId, endpoint, container})` returning `{start, flush, stop}`. Attaches `focusin`, `focusout`, `input` listeners (event delegation on the form container); emits `form_opened`, `focus`, `blur`, `input`, `error`, `correction`, `field_completed`, `form_abandoned` with ISO timestamps + `session_id` + `form_id` + `field_id`. `input` metadata is `{chars}` only — **never the value.**
- [x] [FE] Batching: buffer in memory, flush every **500 ms** if non-empty, max 100 events per request; non-blocking (`fetch`/`sendBeacon`, no awaiting in input handlers). On failure or `navigator.onLine === false`: persist the buffer to **localStorage** and retry on the `online` event / next tick (NFR-2.2). De-duplicate with a client event id if needed so retries don't double-count.
- [x] [FE] Abandonment (D-5): on `pagehide` / `visibilitychange→hidden`, if not submitted, send `form_abandoned` with `sendBeacon`. Before submit, flush pending events.
- [x] [FE] Wire into `FormFill` through one `useEffect` — FormFill only starts/stops the tracker; it does not handle events itself (SPEC §4).
- [x] [BE] `routes/events.js` `POST /events/batch`: validate ≤ 100 events, session exists & matches `form_id`, `event_type` in the 9-value enum, `field_id` belongs to the form or is null, timestamps sane, metadata size-capped and PII-keys stripped; respond **202 immediately**; bulk-insert asynchronously; on `form_abandoned` set session `abandoned` + `ended_at` only if still `active`. Log (don't crash) on insert failure.
- [x] [QA] Tests: tracker unit tests with a fake DOM (event order, 500 ms flush timing with fake timers, batch ≤ 100, localStorage queue on failure and replay on reconnect, no typed text in any payload); API tests (202, bad event rejected, wrong session rejected).
- [x] [QA] Latency check for NFR-1.3: type quickly in a field with tracker on/off; note that handlers only push to an array. Record results.

Acceptance
- [x] Fill a form partly and close the tab → `events` shows focus/input/blur… and a `form_abandoned`; session is `abandoned`.
- [x] Fill + submit → full event sequence + `form_submitted`, session `submitted`.
- [x] Turn network off in DevTools, type, turn on → buffered events arrive; none lost, none duplicated. *(verified with the real tracker in a simulated page and a real outage; DevTools run still yours)*
- [x] `SELECT metadata FROM events` contains no typed text.

---

## Sprint 5 — Analytics engine  ✅ DONE
**Goal:** correct, fast numbers: summary, funnel, per-field metrics — for any date range.
**Why now:** events exist (Sprint 4); the recommendations and the dashboard both consume
these numbers, so they must be right and tested before anything is drawn.
**Branch:** `feature/analytics-engine`
**Open questions at start:** **D-2** (no metrics table), **D-3** (formulas — walk the student
through SPEC §10 with a worked example and get confirmation).

Tasks
- [x] [QA] `server/scripts/seed.js`: generates **synthetic sessions/events** for a demo form (e.g. 5,000 sessions with a realistic shape: one "hard" field with many errors and abandons, one slow field). Parameterised so tests can use small seeds. (Test data is synthetic per SRS §2.6.)
- [x] [QA] **Write unit tests first** for `analyticsEngine.js` with tiny hand-calculated fixtures (include zero sessions, one session, sessions outside the date range, focus without blur, non-linear fill order).
- [x] [BE] `modules/analyticsEngine.js`: `getSummary(db, formId, {from,to})`, `getFunnel(...)`, `getFieldMetrics(...)`. Pure: db passed in, plain objects out, no Express. Efficient SQL aggregation using the indexes; optional tiny in-memory cache keyed by (form, from, to) with short TTL (D-2). Division by zero → 0.
- [x] [BE] `routes/analytics.js`: `GET /analytics/:formId/summary|funnel|fields` with `?from=&to=`, protected + ownership middleware (FR-8.2), input validation of dates.
- [x] [QA] Performance check on the 5,000-session seed: all three endpoints combined ≤ 5 s (NFR-1.2). Record timings; add `EXPLAIN` notes if an index is missing.

Acceptance
- [x] Unit tests pass against hand-computed numbers (18 tests; two deliberate bugs were caught).
- [x] `curl` the three endpoints for the seeded form → JSON shapes match SPEC §6.
- [x] Other admin's token gets 403/404. Date range visibly changes the counts.
- [x] 5,000-session timing recorded in `explanation.md`.

---

## Sprint 6 — Recommendation engine  ✅ DONE
**Goal:** flagged fields and a prioritised High/Medium/Low list from a fixed rule set.
**Why now:** it is a thin layer over the Sprint 5 numbers; it must exist before the
dashboard can show it.
**Branch:** `feature/recommendation-engine`
**Open questions at start:** D-7 (thresholds file), D-12 (persist vs compute), confirm the
starting threshold numbers in SPEC §10 are acceptable for the demo.

Tasks
- [x] [BE] `server/config/thresholds.js`: named constants for abandonment/error/correction/time at Medium and High tiers + minimum-sessions guard; optional env override (D-7).
- [x] [QA] Unit tests first: each rule triggers/doesn't at the boundary; priority ordering; fields below the minimum session count are not flagged; the SRS example (drop right before a field → simplify that field).
- [x] [BE] `modules/recommendEngine.js`: `flagFields(metrics, thresholds)` and `buildRecommendations(db, formId, {from,to})` using analyticsEngine's output; fixed rule set; returns `{priority, field_id, label, reason, suggestion}` sorted High→Medium→Low; each `reason` quotes the actual number (e.g. "38% of sessions that reached 'Resume' abandoned there").
- [x] [BE] `GET /analytics/:formId/recommendations` (protected + ownership) per D-12 (replace previous rows for the form, write new rows to `recommendations`).
- [x] [QA] Seeded demo form produces sensible High/Medium output matching the "hard field" you seeded.

Acceptance
- [x] Endpoint returns sorted recommendations for the seeded form; `recommendations` table is populated.
- [x] Changing a threshold constant changes the output (shows "configurable").
- [x] Engine files import nothing from Express/HTTP (grep check shown to the student).

---

## Sprint 7 — Dashboard UI  ✅ DONE
**Goal:** the admin sees everything in one screen per form, filterable by date.
**Why now:** all data sources are ready and tested; this sprint is purely presentation, so
any wrong number is traced to earlier sprints, not hidden by the UI.
**Branch:** `feature/dashboard`

Tasks
- [x] [FE] `components/Dashboard/`: header with form title + **date-range filter** (from/to; presets optional) → refetches all endpoints (FR-6.2).
- [x] [FE] Summary cards: views, completions, abandonments, completion rate.
- [x] [FE] Recharts: **FunnelChart** (completion funnel), **PieChart as donut** (abandonment points by field), **BarChart** (avg time per field), plus a **field table** (label, avg time, error rate, correction rate, abandonment rate), and a **recommendations panel** with High/Medium/Low badges (don't rely on colour alone).
- [x] [FE] Loading, error, and empty states (a form with zero sessions must not crash or show NaN).
- [x] [FE] Dashboard link from the form list; shows only the admin's own forms.
- [x] [QA] Component tests for empty/loading states; manual check on the 5,000-session seed: page usable and data visible ≤ 5 s (NFR-1.2); responsive check on a narrow window.

Acceptance
- [x] Seeded form shows all four required visuals + recommendations; numbers match the API output. *(charts rendered to images and inspected in light and dark mode; your real-browser click-through still pending)*
- [x] Changing the date range updates every widget.
- [x] New form with no data shows friendly empty states.

---

## Sprint 8 — Hardening, QA, demo  ✅ DONE
**Goal:** prove every requirement is met and the demo can't fail.
**Why last:** verification needs the whole system. Nothing new should be invented here
except the small FR-4.2 item.
**Branch:** `feature/hardening-and-demo` (+ `docs/traceability-matrix`)
**Open questions at start:** **D-6** (retention setting — env var vs in-UI).

Tasks
- [x] [BE] FR-4.2: `EVENT_RETENTION_DAYS` + `server/scripts/purgeOldEvents.js` (dry-run flag); documented in README (or per D-6 outcome).
- [x] [QA] Concurrency demo: script simulating **50 concurrent respondents** filling a form with the tracker's payloads; verify no errors and no lost acknowledged events (NFR-2.1, SRS §2.4).
- [x] [QA] Run through **every row** of the requirements table: for each FR/NFR record *evidence* (test name, command, or screenshot) in `docs/TRACEABILITY.md`. Fix or flag anything unmet.
- [x] [QA] Usability walkthrough for NFR-4.1 (a non-coder builds + publishes in < 10 min) and accessibility check for NFR-4.2 (labels, error text, keyboard, contrast). *(protocol written, contrast measured; the timed run and hands-on keyboard/screen-reader pass need a person: `docs/USABILITY.md`)*
- [x] [BE] Security review: protected routes all behind auth; ownership on every `:formId` admin route; SQL parameterised everywhere; `.env` untracked; HTTPS note for production (NFR-5.2, SRS §3.1).
- [x] [FE/BE] Fresh-clone test: README steps work from scratch on a clean machine/DB.
- [x] [QA] Demo kit: `docs/DEMO.md` — a 5-minute script following the SRS use case (§4.1: respondent fills and abandons at "Resume Upload"), seeded data command, expected screens, backup plan if the network/DB fails.
- [x] Final pass on `explanation.md` so it reads front-to-back as a project report; list of known limitations (e.g. 202-before-insert trade-off, in-memory JWT lost on refresh, localStorage limits).

Acceptance
- [x] `docs/TRACEABILITY.md` has all 22 FR + 14 NFR with evidence; zero blanks. *(3 rows are marked Pending where only a person can provide the evidence)*
- [x] Full demo script runs end-to-end twice in a row on a clean database.
- [ ] Student can answer the viva questions in `explanation.md` without reading them. *(for you: the cheat sheet is at the end of `explanation.md`)*

---

## Traceability tracker (updated at every sprint end)

| Sprint | FR / NFR delivered | Status |
|---|---|---|
| 0 | NFR-5.2 (plain Node/Express/MySQL setup), schema for FR-4.1 | ✅ |
| 1 | FR-8.1, NFR-3.1, NFR-3.3 | ✅ |
| 2 | FR-1.1, 1.2, 1.3, 1.4, FR-8.2, NFR-4.1 (early check) | ✅ built; 2 manual checks pending |
| 3 | FR-2.1, 2.2, 2.3, FR-4.1, NFR-1.1, NFR-4.2, NFR-7.1 | ✅ |
| 4 | FR-3.1, 3.2, 3.3, 3.4, NFR-1.3, NFR-2.1, NFR-2.2, NFR-3.2, NFR-6.1 | ✅ |
| 5 | FR-5.1, 5.2, 5.3, NFR-1.2, NFR-5.1 | ✅ |
| 6 | FR-7.1, 7.2 | ✅ |
| 7 | FR-6.1, 6.2 | ✅ |
| 8 | FR-4.2 + verification of every NFR | ✅ (3 manual checks pending) |
