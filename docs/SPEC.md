# SPEC.md — Distilled SRS + Architecture (single source of truth for building)

Derived from: *Project #39 Case Study & SRS v1.0* (IEEE 830) and *DFUA SE & Architecture
Document*. Originals live in `docs/source/`. If this file and the PDFs disagree, the PDFs win.

**One-line goal:** an admin builds & publishes a form; the respondent's field-level
interactions are recorded in the browser; the server turns them into usability metrics,
charts, and rule-based recommendations.

---

## 1. Scope

**In (v1.0):** form creation, publishing, response + interaction-event capture, storage,
metric computation, dashboard, rule-based recommendations, admin login.
**Out:** SSO/LDAP (simple email+password login instead), multi-tenant/org accounts,
third-party form platforms, ML anomaly detection, payments, native mobile apps.

**Actors:** *Form Admin* (builds forms, reads dashboard; no coding background).
*Form Respondent* (fills a public form; no login; sees a privacy notice).

**Environment:** Chrome/Firefox/Edge, desktop + mobile (responsive). Single Node server +
MySQL. Must support a demo of ≥ 50 concurrent respondents. HTTPS in production, HTTP ok
for local dev. Test data is synthetic.

## 2. Functional requirements (22)

Priority: **H**igh / **M**edium (from architecture report §1.1).

| ID | Requirement | Pri |
|---|---|---|
| FR-1.1 | Authenticated admin creates a form with fields of type text, email, number, dropdown, file upload | H |
| FR-1.2 | Per-field validation rules: required, format, max file size | H |
| FR-1.3 | Publishing generates a unique, shareable, trackable link | H |
| FR-1.4 | Admin can view, edit, or unpublish an existing form | M |
| FR-2.1 | Published form renders for any respondent via its link, no login | H |
| FR-2.2 | Respondent fills at own pace; inline validation errors shown in real time | H |
| FR-2.3 | A successful submission is recorded when all validation rules pass | H |
| FR-3.1 | Timestamped per-field events: focus, input, blur, error, correction, field_completed | H |
| FR-3.2 | Session-level events: form_opened (on load); form_submitted or form_abandoned (on end) | H |
| FR-3.3 | Every event carries session_id, field (name/id), and form_id | H |
| FR-3.4 | Events are batched and sent without noticeably delaying typing/navigation | H |
| FR-4.1 | Persist forms, fields, sessions, events, submissions in the DB | H |
| FR-4.2 | Retain event data ≥ the academic evaluation period; period configurable | M |
| FR-5.1 | Per form: total views, completions, abandonments, completion rate (input: form + date range) | H |
| FR-5.2 | Per field: average time spent, error rate, correction rate | H |
| FR-5.3 | Step-by-step funnel (sessions reaching each field) + abandonment breakdown by field | H |
| FR-6.1 | Dashboard per form: funnel chart, donut of abandonment points, field table (error/correction/time), bar chart of avg time per field | H |
| FR-6.2 | Dashboard filterable by date range | M |
| FR-7.1 | Flag any field whose abandonment rate, error rate, or avg time exceeds a configurable threshold | M |
| FR-7.2 | Prioritised High/Medium/Low recommendations for flagged fields from a fixed rule set (e.g. high abandonment right before a field → simplify that field) | M |
| FR-8.1 | Admin must log in before creating, publishing, or viewing analytics | H |
| FR-8.2 | Admin sees analytics / manages only forms they created | H |

## 3. Non-functional requirements (14)

| ID | Requirement |
|---|---|
| NFR-1.1 | Published form renders ≤ 2 s on standard broadband |
| NFR-1.2 | Dashboard computes + shows metrics for ≤ 5,000 sessions in ≤ 5 s |
| NFR-1.3 | Event capture adds ≤ 50 ms perceptible input latency |
| NFR-2.1 | No data loss for events successfully sent (acknowledged) to the backend; available during demos |
| NFR-2.2 | On network drop, buffer events locally and retry on reconnect |
| NFR-3.1 | Only authenticated admins reach form-builder and dashboard endpoints |
| NFR-3.2 | Event data contains no PII beyond what the admin explicitly adds as form fields |
| NFR-3.3 | Admin credentials stored hashed (bcrypt), never plain text |
| NFR-4.1 | Admin with no coding background builds + publishes a basic form in < 10 min (usability walkthrough) |
| NFR-4.2 | Form-Fill view uses accessible design: visible labels, clear error messages |
| NFR-5.1 | Tracking layer, analytics engine, recommendation engine are separate modules |
| NFR-5.2 | Deployable on any standard Node.js hosting |
| NFR-6.1 | Event pipeline designed so batching/queueing can be added later without a rewrite |
| NFR-7.1 | Respondents see a basic privacy notice that interactions are recorded |

## 4. Architecture

**Three tiers** + one in-browser layer:
- **Client (React SPA):** Admin SPA (login, form list, form builder, dashboard — all behind
  login) and public Form-Fill view. Inside Form-Fill: `eventTracker.js`, a framework-free JS
  module (DOM only) that timestamps events, flushes a batch every **500 ms**, and keeps
  undelivered events in **localStorage**, replaying them on reconnect.
- **Server (Node/Express, `/api/v1`):** five modules — Auth (JWT), Form API, Event API,
  Analytics Engine, Recommendation Engine. The two engines are pure computation modules.
- **Data (MySQL):** 8 tables, FK constraints, UUID primary keys.

### Directory structure (create exactly this)

```
dfua/
├── client/                         React SPA (Vite + Tailwind)
│   └── src/
│       ├── components/
│       │   ├── FormBuilder/        FR-1.1, 1.2  (add/reorder/configure fields)
│       │   ├── FormFill/           FR-2.1, 2.2  (respondent view)
│       │   ├── Dashboard/          FR-6.1, 6.2  (Recharts)
│       │   └── Auth/               FR-8.1       (login; JWT kept in memory)
│       ├── tracker/eventTracker.js FR-3.1–3.4   (standalone, no React)
│       └── api/                    Axios wrappers for every REST endpoint
├── server/
│   ├── routes/   auth.js · forms.js · events.js · analytics.js
│   ├── middleware/ auth.js (JWT verify → req.adminId) · upload.js (Multer)
│   ├── modules/  analyticsEngine.js · recommendEngine.js   (pure, no HTTP)
│   ├── db/       connection.js (mysql2 pool) · schema.sql
│   └── app.js    Express app + middleware wiring
├── docs/  (SPEC.md, PLAN.md, source/)
├── explanation.md
├── .env.example · .gitignore · README.md
```

Allowed additions (not in the report, needed to run/test): `package.json` files, Vite/
Tailwind configs, `server/server.js` (starts listening), `server/config/` (thresholds),
`server/scripts/` (seed, purge), `tests/` folders. Keep the structure above intact.

### Module responsibilities
| Module | Job | Depends on |
|---|---|---|
| FormBuilder | UI to add, reorder, configure fields; calls Form API on save/publish | Form API, Auth ctx |
| FormFill | Renders a published form; delegates ALL field-event handling to eventTracker; handles submit | eventTracker, Form API (public) |
| eventTracker.js | DOM listeners, timestamps, 500 ms batching, localStorage retry | browser DOM only |
| Dashboard | Fetches metrics, renders Recharts, date-range filter | Analytics API |
| analyticsEngine.js | Query sessions/events; funnel + per-field stats; optional cache | db connection (param) |
| recommendEngine.js | Read metrics, apply threshold rules, write recommendation rows | analyticsEngine, db (param) |
| auth middleware | Verify JWT on protected routes, inject `req.adminId` | jsonwebtoken |
| upload middleware | Multer with max size from the field's validation rules; reject oversize with HTTP 400 | multer |

## 5. Database schema (MySQL, `server/db/schema.sql`)

UUID PKs (`CHAR(36)`). FKs enforced. Init from `schema.sql` on first deploy.

| Table | Columns |
|---|---|
| `admins` | admin_id PK · email VARCHAR(255) UNIQUE · password_hash CHAR(60) · created_at TIMESTAMP |
| `forms` | form_id PK · admin_id FK→admins · title VARCHAR(255) · status ENUM('draft','published','unpublished') · share_link VARCHAR(255) UNIQUE · created_at · published_at NULL |
| `fields` | field_id PK · form_id FK→forms · field_type ENUM('text','email','number','dropdown','file') · label VARCHAR(255) · is_required BOOLEAN · position INT · validations JSON · archived_at TIMESTAMP NULL (D-25) |
| `sessions` | session_id PK · form_id FK→forms · started_at · ended_at NULL · status ENUM('active','submitted','abandoned') · ip_hash CHAR(64) |
| `events` | event_id PK · session_id FK · field_id FK NULL · form_id FK · event_type ENUM(9 values: focus,input,blur,error,correction,field_completed,form_opened,form_submitted,form_abandoned) · timestamp TIMESTAMP · metadata JSON NULL |
| `submissions` | submission_id PK · session_id FK UNIQUE · form_id FK · submitted_at |
| `field_responses` | response_id PK · submission_id FK→submissions · field_id FK→fields · value TEXT |
| `recommendations` | rec_id PK · form_id FK→forms · field_id FK→fields · priority ENUM('high','medium','low') · reason TEXT · suggestion TEXT · generated_at |

Relationships: admin 1—N form · form 1—N field · form 1—N session · session 1—N event ·
event N—0..1 field (NULL for session-level events) · session 1—0..1 submission ·
submission 1—N field_response · form 1—N recommendation · recommendation N—1 field.

**Indexes (beyond PKs):**
`events(session_id, timestamp)` idx_events_session_ts ·
`events(form_id, field_id)` idx_events_form_field ·
`sessions(form_id, status)` idx_sessions_form_status ·
`recommendations(form_id, priority)` idx_recs_form_priority ·
`forms(admin_id, status)` idx_forms_admin.

Use `TIMESTAMP(3)` (millisecond precision) for `events.timestamp` — time-per-field needs it.

## 6. REST API (`/api/v1`, JSON; protected = `Authorization: Bearer <jwt>`)

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | /auth/register | Public | Create admin (email, password) |
| POST | /auth/login | Public | `{email,password}` → signed JWT, 8 h expiry |
| GET | /forms | Protected | List this admin's forms |
| POST | /forms | Protected | `{title, fields[]}` → new form_id |
| GET | /forms/:formId | Protected | Full form incl. fields (owner only) |
| PUT | /forms/:formId | Protected | Update title/fields (owner only) |
| PATCH | /forms/:formId/publish | Protected | status=published, generate share_link, return URL |
| PATCH | /forms/:formId/unpublish | Protected | status=unpublished; link stops working |
| GET | /forms/:shareLink/public | Public | Published form definition for respondents |
| POST | /sessions | Public | Create session on form load → session_id |
| POST | /forms/:formId/submit | Public | `{session_id, responses[]}` → mark submitted, store responses |
| POST | /events/batch | Public | ≤ 100 events/call; respond **HTTP 202** immediately, insert asynchronously |
| GET | /analytics/:formId/summary | Protected | `{views, completions, abandonments, completion_rate}` |
| GET | /analytics/:formId/funnel | Protected | `[{field_id,label,reached,dropped,drop_rate}]` |
| GET | /analytics/:formId/fields | Protected | `[{field_id,label,avg_time_ms,error_rate,correction_rate,abandonment_rate}]` |
| GET | /analytics/:formId/recommendations | Protected | `[{priority,field_id,label,reason,suggestion}]` sorted High→Medium→Low |

All analytics endpoints take optional `?from=&to=` (FR-6.2). Ownership: middleware compares
`req.adminId` (from JWT) with the form's `admin_id` **before** any query (FR-8.2). Event
fields: `session_id, form_id, field_id (null for session-level), event_type, timestamp
(ISO-8601), metadata (optional JSON, never PII)`.

## 7. Key design decisions (already made — do not re-litigate)

| Area | Choice | Why |
|---|---|---|
| Frontend | React (Vite) + Tailwind | component model, fast reload, no separate stylesheet |
| Charts | Recharts (FunnelChart, BarChart, PieChart) | maps 1:1 to FR-6.1 |
| Auth | JWT stateless, 8 h expiry; bcrypt cost 12 | no session table; NFR-3.3 |
| DB | MySQL relational | FK relationships fit forms→fields→sessions→events |
| Event delivery | 500 ms client flush (max 100/batch) + localStorage retry queue | NFR-1.3, NFR-2.2, FR-3.4 |
| File upload | Multer, disk storage | native to Express; max size at middleware |
| Recommendations | Fixed rule/threshold engine, no ML | SRS §1.2 excludes ML |
| Data isolation | admin_id FK + ownership middleware | FR-8.2 enforced server-side |
| Transport | HTTPS prod, HTTP local dev | SRS §3.1 |
| Module boundaries | engines are pure Node modules | NFR-5.1; unit-testable without Express |

## 8. Traceability — business goal → components (SRS §1.4)

| Business goal | Requirements | Component |
|---|---|---|
| Admin builds/publishes forms with no code | FR-1.1–1.4, FR-8.1, NFR-4.1 | Form Builder UI + Form API |
| Capture field-level interaction events | FR-3.1–3.4, NFR-1.3, NFR-2.2 | eventTracker.js + Event API |
| Compute usability metrics | FR-5.1–5.3, NFR-1.2 | analyticsEngine.js |
| Interactive dashboard | FR-6.1–6.2 | Dashboard UI + Analytics API |
| Auto-generated recommendations | FR-7.1–7.2 | recommendEngine.js |
| Working prototype in a semester | all 22 FRs | all modules |

---

## 9. Decisions & gap resolutions

The documents leave a few things open. Defaults below are what the build assistant should **propose**
at the relevant sprint start; the student confirms, then the status changes to ✅ Confirmed.
The build assistant appends new decisions here (ID, date, question, answer, reason).

| ID | Gap | Proposed default | Asked in | Status |
|---|---|---|---|---|
| D-1 | **File upload endpoint missing** from API list (Multer is required, FR-1.1/1.2) | Add one public endpoint `POST /forms/:formId/upload` (multipart; Multer enforces the field's max size; returns a stored-file reference). The reference becomes that field's value in `/submit`, so `/submit` stays JSON as documented. This is the only API addition. | Sprint 3 | ✅ Confirmed 2026-11-16 (owner delegated, default used) |
| D-2 | **Metrics Store (D3)** appears in the DFD but there is no table for it (schema = 8 tables) | Compute metrics on demand from `sessions`/`events`; optional small in-memory cache in analyticsEngine ("optionally caches"). No 9th table. | Sprint 5 | ✅ Confirmed 2026-11-16 (owner delegated, default used; D-3 refined by D-20) |
| D-3 | **Metric formulas** are not defined | Use the definitions in §10 below. | Sprint 5 | ✅ Confirmed 2026-11-16 (owner delegated, default used; D-3 refined by D-20) |
| D-4 | **Who writes `form_submitted`?** | The server, inside `/submit` (same transaction that marks session submitted) — authoritative, no duplicates. Tracker flushes pending events before submitting. | Sprint 3 | ✅ Confirmed 2026-11-16 (owner delegated, default used) |
| D-5 | **Abandonment detection** (tab closed = no more requests) | Tracker sends `form_abandoned` via `navigator.sendBeacon` on `pagehide`/`visibilitychange→hidden`. Server also treats `active` sessions idle > 30 min as abandoned when computing analytics. | Sprint 4 | ✅ Confirmed 2026-11-16 (owner delegated, default used) |
| D-6 | **FR-4.2 retention "configurable by Admin"** — no schema field for it | `.env` value `EVENT_RETENTION_DAYS` (default 180) + `server/scripts/purgeOldEvents.js`. Ask in Sprint 8 whether the evaluator needs an in-UI setting (that would add a column — a schema change). | Sprint 8 | ✅ Confirmed 2026-11-16 (owner delegated, default used: .env setting, no in-UI control, no schema change) |
| D-7 | **FR-7.1 "configurable threshold"** | Thresholds in `server/config/thresholds.js` (named constants, optional env override). | Sprint 6 | ✅ Confirmed 2026-11-16 (owner delegated, default used) |
| D-8 | **Drag-and-drop** in builder, no library named | Native HTML5 drag-and-drop plus ▲/▼ buttons (keyboard-accessible). No new dependency. | Sprint 2 | ✅ Confirmed 2026-11-16 |
| D-9 | **Rendering/event "field name"** — FR-3.3 says name, API uses `field_id` | Use `field_id` everywhere (UUID); labels resolved by joining `fields`. | Sprint 4 | ✅ Confirmed 2026-11-16 (owner delegated, default used) |
| D-10 | **Test tooling** not specified | Vitest (client + server pure modules), supertest for API routes. Dev dependencies only. | Sprint 0 | ✅ Confirmed 2026-11-16 |
| D-13 | **Node version** — plan targets Node 20 LTS, student has Node 26.7.0 | Keep Node 26; set `"engines": {"node": ">=20"}` and note in README. MySQL is 8.4.13 (Homebrew `mysql@8.4`). | Sprint 0 | ✅ Confirmed 2026-11-16 |
| D-11 | **`ip_hash`** needs a salt | SHA-256 of `IP + IP_HASH_SALT` (new `.env` key). Raw IP never stored. | Sprint 3 | ✅ Confirmed 2026-11-16 (owner delegated, default used) |
| D-12 | **Recommendations: persist or compute?** Engine "writes rows"; API only reads | `GET …/recommendations` runs the engine for the requested range, replaces that form's previous rows, writes new rows, returns them sorted. | Sprint 6 | ✅ Confirmed 2026-11-16 (owner delegated, default used) |
| D-14 | **Minimum password length** not stated in SRS | 8 characters (max 72, bcrypt's limit). Email format checked, stored lower-case. | Sprint 1 | ✅ Confirmed 2026-11-16 |
| D-15 | **Client UI test tooling** (login form, protected redirect) | Dev-only `jsdom` + `@testing-library/react`. | Sprint 1 | ✅ Confirmed 2026-11-16 |
| D-16 | **Someone else's form / unknown form** — 403 or 404? | 404 for both (does not reveal that another admin's form id exists). | Sprint 2 | ✅ Confirmed 2026-11-16 |
| D-17 | **Form-builder details the SRS leaves open** (implementation choices) | (a) `PUT` keeps `field_id` for fields sent back with their id, inserts new ones, deletes missing ones; deleting a field that already has events/responses was refused with 409 - replaced by archiving, see D-25. (b) `validations.format` (`email`/`number`) is only for `text` fields; `email`/`number` types imply their format. (c) Dropdown needs ≥ 2 options; file `maxFileSizeMB` default 5, max 25; max 50 fields per form. (d) Re-publishing keeps the same share link. (e) Unpublish only allowed from `published`. | Sprint 2 | ⏳ Applied, confirm at sprint review |
| D-18 | **Respondent-side details the SRS leaves open** | (a) Upload endpoint takes the field in the query string: `POST /forms/:formId/upload?field_id=…`; the stored file name is `<field_id>-<random uuid>` and that name is the value sent to `/submit`, so a file reference can only be used for the field it was uploaded for. (b) Validation errors reply `400 {error, fieldErrors:{field_id: message}}`. (c) Text answers max 5000 chars. (d) Only non-empty answers are stored in `field_responses`. (e) A form that is unpublished/unknown gives 404 to respondents; an already-submitted session gives 409. | Sprint 3 | ⏳ Applied, confirm at review |
| D-19 | **Event pipeline details the SRS leaves open** | (a) Every event carries a client-made `event_id` (UUID); the server inserts with `ON DUPLICATE KEY` so a retried batch never double-counts. (b) `metadata` uses an **allowlist**: only `chars` (number), `rule`, `reason` (short lowercase codes) survive; anything else is dropped (NFR-3.2). (c) Clients may not send `form_submitted` (server-only, D-4). (d) Timestamps must be within 7 days past / 5 min future. (e) A whole batch is rejected (400) if any event is invalid; clients drop 4xx batches and retry network errors / 5xx. (f) `error` events are detected by the tracker from the `aria-invalid` attribute turning true, so FormFill never handles events itself. (g) `form_abandoned` is ignored for sessions that are no longer `active`; a session marked abandoned by a tab-hide can still be submitted later (`/submit` blocks only `submitted`). (h) The connection pool runs in UTC (`SET time_zone='+00:00'`). | Sprint 4 | ⏳ Applied, confirm at review |
| D-20 | **Refinements to the §10 metric formulas** so realistic data gives correct numbers | (a) **Abandonment point** of a session = the field of its *last `focus` event* (what the tracker records in `form_abandoned.field_id`; also used for stale sessions that never sent one). `dropped(n)` = abandoned sessions whose abandonment point is field n (so someone who submits without touching a later optional field is not a drop, and someone still filling is not yet a drop); `abandonment_rate(n)` = that count ÷ sessions that focused n. In an ordinary top-to-bottom visit this equals the §10 formula `reached(n) − reached(n+1)`. (b) `reached(n)` = sessions whose furthest focused field has position ≥ n. (c) `error_rate` / `correction_rate` count only sessions that also focused the field (submit-time validation can flag fields nobody visited). (d) `avg_time_ms` = mean over sessions of the summed durations of *focus immediately followed by blur* on that field, over sessions with at least one such pair. (e) A session still `active` after 30 minutes counts as abandoned (D-5); one still `active` within 30 min is "in progress" (counted in `views` only). (f) Range = `started_at` between `from` and `to`, both inclusive; a date-only `to` means the end of that day (UTC). (g) Rates are fractions 0-1 rounded to 4 decimals; `avg_time_ms` is a whole number; 0 when the denominator is 0. (h) No cache (D-2): queries are fast enough, and a cache would show stale numbers. | Sprint 5 | ⏳ Applied, confirm at review |
| D-21 | **Recommendation-engine details the SRS leaves open** | (a) **Three tiers per metric** because FR-7.2 needs Low as well as Medium/High: abandonment 8% / 15% / 30%, error 10% / 20% / 40%, correction 10% / 20% / 35%, average time 12 s / 20 s / 40 s (Low / Medium / High; "≥" triggers). Medium/High abandonment, error and time are the §10 values; the Low tier and the correction tier are additions. Minimum 5 sessions reaching a field. Every value can be overridden with an env var `THRESHOLD_<METRIC>_<TIER>` (e.g. `THRESHOLD_ABANDONMENT_HIGH=0.25`); a bad value stops the server at start-up with a clear message. (b) One recommendation **per rule hit** (a field can have several); sorted High → Medium → Low, then by rule order (abandonment, drop-before, error, correction, time), then field order. (c) Rule 2 ("drop immediately before a field" -> simplify the NEXT field) fires only when the previous field looks fine on its own (error rate and average time below their Medium tiers); otherwise the previous field's own difficulty is the likelier cause and Rule 1 already covers it. (d) A field reached by 1-4 sessions gets one Low note "not enough data yet" instead of rule flags (this is how the reason says so); fields nobody reached get nothing. (e) The API returns priority in lower case (`high`/`medium`/`low`), as stored. | Sprint 6 | ⏳ Applied, confirm at review |
| D-22 | **Recommendations panel is grouped per field; API adds `rule`** | The flat list repeated a field name up to four times and never said what High/Medium/Low meant. The dashboard now shows one card per field (ordered by its worst problem), a legend for the three priorities, and a plain-English name for each problem. To name the problem without parsing sentences, `GET /analytics/:formId/recommendations` now also returns the `rule` key (abandonment, drop_before, error, correction, time, not_enough_data). Nothing else about the list changes, and the saved rows in `recommendations` are unchanged. | Post-sprint review | ⏳ Applied, confirm at review |
| D-23 | **Visual design of the whole app** | One style sheet (`client/src/index.css`) gives every page the same colours (warm paper ground, near-black ink, one blue for links and focus, light and dark), a serif display face for headings and big numbers with the system sans for text (no web fonts, so the demo works offline), one solid and one outline button, one input style, and hover/press feedback. Pure styling: no new dependency, no new feature, no change to behaviour or API. The chart palette in `dashboard.css` is unchanged. Dashboard layout: summary strip, charts on the left, advice on the right. | Post-sprint review | ⏳ Applied, confirm at review |
| D-24 | **Product name shown in the UI: FormLens** | "DFUA" is the project code name; the interface shows **FormLens** (top bar, login page, browser tab) with the full title "Digital Form Usability Analyzer" on the login page, the tab title and the README heading. Folder, database, user and code names stay `dfua`, so nothing in the setup changes. | Post-sprint review | ✅ Chosen by the user |
| D-25 | **Removing a field that has data archives it** | The admin may edit a form at any time. When a saved form no longer contains a field: if the field has no events or answers it is deleted; otherwise `fields.archived_at` is set (one new nullable column, still 8 tables). Archived fields are hidden from respondents, the editor, the publish check, uploads and every per-field analytics widget (funnel, donut, time chart, field table, recommendations). Their events and answers stay, so form-level totals (views, completions, abandonments, completion rate) do not change. Late events for an archived field (a respondent with the old page open) are still accepted. `npm run db:init` adds the column to an existing database. Supersedes the 409 rule in D-17a. | Post-sprint review | ✅ Chosen by the user |
| D-26 | **Stricter formats: 10-digit phone, tighter email** | A Short-text field can be set to check "A phone number (10 digits)": exactly 10 digits, no spaces, `+91` or dashes (`validations.format = 'phone'`). Email now needs `name@domain.tld` with a last part of 2+ letters and no empty parts (`a@b`, `a@b.c`, `a..b@x.com` are refused). Same rules in the browser (`validate.js`) and the server (`forms.js`). Fields left on "Anything" stay unchecked, by design. The demo form's Phone field uses the new format. | Post-sprint review | ✅ Chosen by the user |
| D-27 | **Light/dark toggle and new fonts** | A sun/moon button (top bar, login page, respondent form) switches light and dark. No saved choice = follow the computer's setting; a choice is kept in the browser (`localStorage`, key `formlens-theme`) and applied before first paint, so there is no flash. Fonts: **Bricolage Grotesque** (headings, wordmark, big numbers) and **Instrument Sans** (everything else), both SIL OFL variable fonts, self-hosted in `client/public/fonts` (no internet needed, no new npm dependency). Replaces the system serif. | Post-sprint review | ✅ Chosen by the user |

## 10. Metric & event definitions (default for D-3; confirm in Sprint 5)

**Event semantics (tracker, Sprint 4):**
- `form_opened` — session created and form rendered.
- `focus` / `blur` — field gains / loses focus.
- `input` — value changed (throttled; metadata may hold only `{chars: n}`, **never the text**).
- `error` — a validation rule failed for the field (on blur or submit).
- `correction` — respondent edits a field that was previously flagged `error` or already
  `field_completed`.
- `field_completed` — field blurred with a non-empty value that passes validation.
- `form_submitted` — successful submit (server-written, D-4).
- `form_abandoned` — session ended with no submit (D-5), `field_id` = last field reached.

**Metrics (analyticsEngine, Sprint 5)** — all restricted to sessions whose `started_at` is
inside `[from, to]`:
- **views** = sessions (one `form_opened` each). **completions** = sessions `submitted`.
  **abandonments** = sessions `abandoned` (incl. stale `active`, D-5).
  **completion_rate** = completions ÷ views (0 when views = 0 — never NaN).
- **reached(field n)** = sessions with a `focus` on field at position ≥ n (non-increasing
  funnel). **dropped(n)** = reached(n) − reached(n+1); for the last field,
  reached − completions. **drop_rate** = dropped ÷ reached.
- **avg_time_ms(field)** = mean over sessions of total focus→blur duration on that field
  (sum of all focus/blur pairs in the session). Ignore unmatched focus with no blur.
- **error_rate(field)** = sessions with ≥ 1 `error` on field ÷ sessions that focused it.
- **correction_rate(field)** = sessions with ≥ 1 `correction` ÷ sessions that focused it.
- **abandonment_rate(field)** = abandoned sessions whose last-reached field is this one ÷
  sessions that focused it. The donut chart uses the raw counts per field.

**Recommendation rules (recommendEngine, Sprint 6)** — thresholds are constants (D-7);
suggested starting values: abandonment_rate ≥ 15% (Medium) / ≥ 30% (High); error_rate ≥
20% / ≥ 40%; avg_time_ms ≥ 20 s / ≥ 40 s. Rules (fixed set):
1. High abandonment at a field → "Simplify or make this field optional / reduce effort."
2. High drop_rate immediately *before* a field → "Simplify the next field (the field
   after the drop)." *(the SRS's own example)*
3. High error_rate → "Clarify the label, add an example/placeholder, relax or explain the
   validation rule."
4. High correction_rate → "Add input hints / format masks."
5. High avg_time → "Split, shorten, or add help text; consider if the field is needed."
Priority = highest severity among rules hit; ties broken by abandonment first. Skip fields
with too few sessions (< 5) to avoid noise, and say so in the `reason`.
