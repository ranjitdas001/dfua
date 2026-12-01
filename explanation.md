# explanation.md — The DFUA build log, in plain English

> Written by the build assistant *while* building, for the student team. Read top to bottom to
> understand the whole project. Newest entries are at the bottom. Rules: see the project rules file (§4).
> Start with the Big Picture and the Glossary; then the build log; the last sections list the known
> limitations and likely viva questions.

## Big Picture (keep updated)

DFUA has three layers. The **browser** shows pages (React). The **server** (Node + Express)
answers requests and does the sums. The **database** (MySQL) remembers everything.
Think of DFUA as a restaurant with a hidden observer: the **admin** designs a menu (the
form), **respondents** order from it, and a quiet observer notes at which dish each person
hesitated, made a mistake, or walked out, then a report says which dish to fix first.

```
Respondent's browser ──events──▶ Express API ──▶ MySQL ◀── Analytics Engine ◀── Dashboard (Admin)
        ▲ form + tracker            (Auth, Forms,          └▶ Recommendation Engine
        └── Form API ───────────────  Events)
```

**The life of one piece of data, start to finish**
1. An admin logs in (JWT ticket), builds a form (rows in `forms` and `fields`) and publishes it: the server makes an unguessable link.
2. A respondent opens the link (no login). The page asks for the form, starts a **session**, and shows a privacy notice.
3. While they fill it in, the **event tracker** (a small DOM-only script) notes *which* field, *when*, errors and corrections, never *what* they typed. Every 500 ms it sends a batch; if the network drops, events wait in the browser and are re-sent with the same ids.
4. The **Event API** checks each batch, replies 202 at once, and saves the events (rows in `events`). Submitting writes the answers (`submissions`, `field_responses`); leaving the page marks the session abandoned.
5. The **analytics engine** reads sessions and events and computes views, completions, the funnel, and per-field time, errors and corrections. The **recommendation engine** compares those with the thresholds and writes advice (`recommendations`).
6. The **dashboard** draws it: tiles, funnel, donut, bar chart, table, recommendations, all filtered by one date range.

**How the code is split (NFR-5.1)**: `eventTracker.js` (browser DOM only), `analyticsEngine.js` and `recommendEngine.js` (pure: database in, plain objects out) are three separate modules; a test for each checks it imports no framework. Everything an admin can reach goes through one login check and one "is this your form?" check.

**Final numbers:** 8 tables, 19 API endpoints (the 16 in SPEC §6 plus file upload, a health check and `/auth/me`), 185 server tests and 86 client tests, all passing.

## Glossary (add terms as they appear)

| Term | Plain meaning |
|---|---|
| Session | One person's visit to one form, from opening it to submitting or leaving |
| 3-tier | Three layers: browser (client), server, database. Each does one job |
| REST API | A set of web addresses (endpoints) the browser calls to get or change data, e.g. `GET /api/v1/health` |
| Endpoint | One address + method on the API, e.g. `POST /auth/login` |
| JWT | A signed "ticket" the server hands you at login; you show it on later requests to prove who you are |
| bcrypt | A one-way scrambler for passwords. You can check a password against it but never recover it |
| FK (foreign key) | A column that points at a row in another table, so the database refuses broken links |
| UUID | A long random ID like `3f2a...`, used instead of 1, 2, 3 so IDs can't be guessed |
| SPA | Single-page app: one page that swaps its content without reloading |
| Middleware | A step every request passes through before the real handler (e.g. "is this person logged in?") |
| Connection pool | A few database connections kept open and lent out, faster than opening a new one each time |
| Schema | The blueprint of the database: tables, columns, links |
| Vite | The tool that runs the React app in development and builds it for release |
| Tailwind | A way to style pages with small class names like `p-6` instead of writing CSS files |
| Proxy (Vite) | Dev trick: the Vite server forwards `/api/...` calls to Express, so the browser sees one address |
| CORS | A browser safety rule: a page may only call servers that say "this origin is allowed" |
| Recharts | The chart library the dashboard uses (funnel, donut and bar charts) |
| Lazy loading | Downloading a part of the app only when it is first needed |
| Ordinal ramp | Colours that go in order from light to dark, for things with a natural order such as funnel stages |
| Threshold | A cut-off number: a metric at or above it triggers a flag |
| Rule engine | Code that applies a fixed list of if-this-then-that rules (no learning) |
| Pure module | Code that only takes inputs and returns outputs, with no web server, screen or hidden state involved |
| Seeded random | Random numbers that repeat exactly when you use the same starting number (seed) |
| Window function | An SQL feature that calculates over neighbouring rows; powerful but slow on big tables |
| Event delegation | One listener on a parent catches events from all children, instead of one per input |
| Idempotent | Doing it twice has the same effect as doing it once (a retried event isn't counted twice) |
| Allowlist | Keep only what is explicitly permitted and drop everything else |
| sendBeacon | A browser call that sends data reliably even while the page is closing |
| Session lock | Making other requests wait while one finishes, so two clicks can't both succeed |
| Salted hash | A scrambled value made from data plus a secret, so it can't be turned back into the data |
| Transaction | A group of database changes that all happen or none do |
| Multer | The Express add-on that receives uploaded files and can limit their size |
| Ownership check | Server rule: a form can only be touched by the admin who created it |
| Interceptor | A checkpoint every request passes through; ours adds the login ticket to each one |
| React context | A shared box of data any component can read without passing it down by hand |
| Vitest / supertest | Vitest runs our tests. Supertest lets a test call the API without opening a real port |

## Requirement → Where it lives (keep updated)

Full evidence per requirement (test names, measurements): `docs/TRACEABILITY.md`.

| Requirement | Status | Built in (files) | Sprint |
|---|---|---|---|
| FR-1.1 - Create form with 5 field types | built (Sprint 2) | `server/routes/forms.js`, `client/src/components/FormBuilder/*` | 2 |
| FR-1.2 - Per-field validation rules | built (Sprint 2) | `server/routes/forms.js` (rules), `server/middleware/upload.js` (file size), `FieldEditor.jsx` | 2 |
| FR-1.3 - Publish gives shareable link | built (Sprint 2) | `server/routes/forms.js` (publish), `FormEditor.jsx`, `FormList.jsx` | 2 |
| FR-1.4 - View, edit, unpublish a form | built (Sprint 2) | `server/routes/forms.js` (GET/PUT/unpublish), `FormList.jsx`, `FormEditor.jsx` | 2 |
| FR-2.1 - Public form renders via link | built (Sprint 3) | `server/routes/forms.js` (public), `client/src/components/FormFill/FormFill.jsx` | 3 |
| FR-2.2 - Inline validation while filling | built (Sprint 3) | `FormFill/validate.js`, `FormFill.jsx` | 3 |
| FR-2.3 - Successful submission recorded | built (Sprint 3) | `server/routes/forms.js` (submit) | 3 |
| FR-3.1 - Per-field events | built (Sprint 4) | `client/src/tracker/eventTracker.js` | 4 |
| FR-3.2 - Session-level events | built (Sprint 4) | `eventTracker.js` (opened, abandoned), `server/routes/forms.js` (submitted) | 4 |
| FR-3.3 - Events carry session, field, form IDs | built (Sprint 4) | `eventTracker.js`, `server/routes/events.js` (checked) | 4 |
| FR-3.4 - Batched, non-blocking send | built (Sprint 4) | `eventTracker.js` (500 ms batches), `server/routes/events.js` (202) | 4 |
| FR-4.1 - Persist forms, fields, sessions, events, submissions | built (Sprints 3-4) | `schema.sql`, `routes/forms.js`, `routes/sessions.js`, `routes/events.js` | 3 |
| FR-4.2 - Configurable event retention | built (Sprint 8) | `server/scripts/purgeOldEvents.js`, `EVENT_RETENTION_DAYS` in `.env`, README | 8 |
| FR-5.1 - Per-form summary numbers | built (Sprint 5) | `server/modules/analyticsEngine.js` (getSummary), `server/routes/analytics.js` | 5 |
| FR-5.2 - Per-field time/error/correction | built (Sprint 5) | `analyticsEngine.js` (getFieldMetrics), `routes/analytics.js` | 5 |
| FR-5.3 - Funnel + abandonment by field | built (Sprint 5) | `analyticsEngine.js` (getFunnel + abandonment), `routes/analytics.js` | 5 |
| FR-6.1 - Dashboard charts + field table | built (Sprint 7) | `client/src/components/Dashboard/*` (funnel, donut, field table, bar chart) | 7 |
| FR-6.2 - Dashboard date-range filter | built (Sprint 7) | `DateRangeFilter.jsx`, `Dashboard.jsx` (refetch all widgets) | 7 |
| FR-7.1 - Flag fields over thresholds | built (Sprint 6) | `server/config/thresholds.js`, `server/modules/recommendEngine.js` (flagFields) | 6 |
| FR-7.2 - Prioritised recommendations | built (Sprint 6) | `recommendEngine.js`, `GET /analytics/:formId/recommendations` | 6 |
| FR-8.1 - Login required for admin features | built (Sprint 1) | `server/routes/auth.js`, `server/middleware/auth.js`, `client/src/components/Auth/*` | 1 |
| FR-8.2 - Admin sees only own forms | built (Sprint 2) | `server/middleware/ownership.js`, `server/routes/forms.js` | 2 |
| NFR-1.1 - Form renders in 2 s | server side measured; browser stopwatch pending | page/API ~3 ms locally, respondent bundle ~110 KB gzipped (charts excluded); needs a real-browser stopwatch | 3 |
| NFR-1.2 - Dashboard for 5,000 sessions in 5 s | built, measured | API 4 requests in parallel ~0.6 s on 5,000 sessions (limit 5 s); drawing is instant; spikes to ~2 s on a busy laptop | 5 |
| NFR-1.3 - Tracking adds at most 50 ms | built, measured | ~16 µs per key added (`trackerLatency.test.js`) | 4 |
| NFR-2.1 - No loss of acknowledged events | built (Sprint 4) | idempotent save + retry in `routes/events.js`; 202-before-save caveat | 4 |
| NFR-2.2 - Buffer events offline, retry | built (Sprint 4) | localStorage queue + retry in `eventTracker.js` | 4 |
| NFR-3.1 - Only authenticated admins reach admin endpoints | built (Sprint 1) | `server/middleware/auth.js` (admin routes added later reuse it) | 1 |
| NFR-3.2 - No PII in events | built (Sprint 4) | tracker sends length only; allowlist in `routes/events.js` | 4 |
| NFR-3.3 - Passwords hashed with bcrypt | built (Sprint 1) | `server/routes/auth.js` (bcrypt cost 12) | 1 |
| NFR-4.1 - Non-coder builds a form in under 10 min | built; timed walkthrough pending | `FormEditor.jsx` defaults + one-click publish; protocol in `docs/USABILITY.md` (needs a non-coder) | 2 |
| NFR-4.2 - Accessible Form-Fill view | verified; manual keyboard/screen-reader pass pending | `FormFill.jsx`; contrast 4.84:1 or better for all colours (`docs/USABILITY.md`) | 3 |
| NFR-5.1 - Tracker, engines are separate modules | all three modules built | `eventTracker.js`, `analyticsEngine.js`, `recommendEngine.js` (each has a test that it imports no framework) | 0 |
| NFR-5.2 - Runs on standard Node hosting | verified (Sprint 8) | plain Node + Express + MySQL; README steps work on a fresh clone with an empty database | 0 |
| NFR-6.1 - Pipeline can add queueing later | built (Sprint 4) | `enqueue()` in `routes/events.js` | 4 |
| NFR-7.1 - Privacy notice for respondents | built (Sprint 3) | privacy notice in `FormFill.jsx` | 3 |

## Why the sprints are in this order

We build in the order things depend on each other. First the foundation (Sprint 0), so
every later piece has a place to go. Then login (1), because everything an admin does must be
protected from day one. Then forms (2): nobody can fill a form that doesn't exist. Then the
respondent side (3), a plain working form with no tracking. Then the event tracker (4), which
needs that form to watch. Then the numbers (5) and recommendations (6), which need events to
count. The dashboard comes late (7) because it only draws what earlier sprints computed. The
last sprint (8) checks every requirement and prepares the demo.

---

## Build log

### Entry template (copy for each step)

```
### [Sprint N · Step N.M] Short title — YYYY-MM-DD
**Built:** …
**Why this, why now:** … (FR/NFR IDs)
**How it works (simple terms):** …
**Files:** `path` — what it does
**Try it:** exact command / click
**If asked in a viva:** Q → short answer
```

*(Entries start below this line.)*

### [Sprint 0 · Step 0.1] Git, .gitignore, environment files — 2026-11-16
**Built:** A git repository on branch `feature/project-scaffold`, a `.gitignore`, a `.env.example` template and a real `.env`.
**Why this, why now:** Every later step needs the repo and settings in place (NFR-5.2). `.env` holds secrets, so git must ignore it before anything else is saved.
**How it works (simple terms):** `.env` is a private notes card of settings (database password, secret keys). `.env.example` is the same card with the secrets blanked out, safe to share. `.gitignore` tells git "never record these files". We checked with `git check-ignore` that `.env` is really ignored. We use Node's own `--env-file` flag to load `.env`, so we need no extra `dotenv` package.
**Files:** `.gitignore` - files git skips · `.env.example` - template, committed · `.env` - real values, never committed.
**Try it:** `git check-ignore -v .env` prints the `.gitignore` rule that hides it.
**If asked in a viva:** Why not commit `.env`? → It contains passwords and keys; anyone with the repo would have them.

### [Sprint 0 · Step 0.2] Server skeleton and health check — 2026-11-16
**Built:** The `server/` folder from SPEC §4 with `app.js`, `server.js`, empty route/middleware/module files, and `GET /api/v1/health`.
**Why this, why now:** It gives every later sprint its place and proves Express runs (NFR-5.1, NFR-5.2). Empty files carry a comment naming the requirement and sprint, so each file is traceable.
**How it works (simple terms):** `app.js` builds the Express app: it reads JSON, adds a CORS rule, and mounts the four route files under `/api/v1`. `server.js` only starts listening on a port. They are separate so tests can use the app without opening a port. A central error handler at the bottom turns any error into a JSON reply. CORS is a few lines we wrote ourselves, because the `cors` package is not in the approved stack.
**Files:** `server/app.js` - builds the app · `server/server.js` - starts it · `server/routes/*.js` - empty endpoint groups · `server/middleware/*.js`, `server/modules/*.js` - placeholders · `server/tests/health.test.js` - smoke test.
**Try it:** `cd server && npm run dev`, then open http://localhost:3000/api/v1/health.
**If asked in a viva:** Why split app.js and server.js? → So supertest can call the app directly in tests.

### [Sprint 0 · Step 0.3] Database schema, connection pool, db:init — 2026-11-16
**Built:** `schema.sql` with the 8 tables and 5 indexes, a MySQL connection pool, and `npm run db:init`. MySQL 8.4.13 was installed with Homebrew, with a `dfua` database and a dedicated `dfua_user` (not root).
**Why this, why now:** FR-4.1 needs data stored, and every later sprint reads or writes these tables. Getting the schema right now avoids rework.
**How it works (simple terms):** Tables are spreadsheets with strict rules. A foreign key (FK) is a column that must match a row in another table, e.g. every `field` must belong to a real `form`. An index is like a book's index: it lets MySQL find rows without reading everything. `events.timestamp` uses millisecond precision, because time-per-field needs it. The script uses `CREATE TABLE IF NOT EXISTS`, so running it twice is safe. It uses `multipleStatements` only in this one-off script, never in the app's pool.
**Files:** `server/db/schema.sql` - the 8 tables, 5 indexes · `server/db/connection.js` - shared pool · `server/scripts/dbInit.js` - applies the schema.
**Try it:** `cd server && npm run db:init`, then in MySQL: `SHOW TABLES;` (8 rows) and `SHOW INDEX FROM events;`.
**If asked in a viva:** Why UUIDs, not 1, 2, 3? → They can't be guessed, so a user can't try the next number to reach someone else's form. Why a separate DB user? → It can only touch `dfua`, so a bug or leak can't harm other databases.

### [Sprint 0 · Step 0.4] Client skeleton — 2026-11-16
**Built:** `client/` with Vite, React and Tailwind, the folder layout from SPEC §4, five placeholder pages with react-router, and an Axios instance on `/api/v1`.
**Why this, why now:** Sprints 1-7 each add real screens at these addresses. Routes exist now, so later work only fills in pages (FR-8.1, FR-1.x, FR-2.1, FR-6.1).
**How it works (simple terms):** The router matches the address bar to a page: `/login`, `/admin/forms`, `/admin/forms/:id/edit`, `/admin/forms/:id/dashboard`, `/f/:shareLink`. The `:id` parts are blanks filled by whatever is in the URL. The Vite proxy forwards `/api/...` to Express on port 3000, so the browser only talks to port 5173.
**Files:** `client/vite.config.js` - Vite, Tailwind, proxy · `client/src/App.jsx` - route table · `client/src/main.jsx` - entry · `client/src/api/client.js` - Axios instance · `client/src/components/*` - placeholder pages · `client/src/tracker/eventTracker.js` - empty, no React · `client/src/tests/api.test.js` - smoke test.
**Try it:** `cd client && npm run dev`, then open http://localhost:5173/login, then try the other four addresses.
**If asked in a viva:** Why a proxy? → In dev the app and API run on different ports; the proxy avoids browser cross-origin trouble.

### [Sprint 0 · Step 0.5] Tests, README, requirement table — 2026-11-16
**Built:** One smoke test in each package, a root `README.md`, and the full Requirement → Where it lives table (22 FR + 14 NFR) at the top of this file.
**Why this, why now:** From now on every change can be checked with `npm test`, and a new team member can set the project up from the README alone.
**How it works (simple terms):** The server test calls `/api/v1/health` with supertest and expects `{status:'ok'}`. The client test checks the Axios base URL. They are small on purpose: they prove the tools work.
**Files:** `README.md` - setup and run steps · `server/tests/health.test.js` · `client/src/tests/api.test.js`.
**Try it:** `cd server && npm test` and `cd client && npm test`.
**If asked in a viva:** Why test an empty app? → So the test setup is proven before real code depends on it.

### [Sprint 0 · Summary] Foundation and scaffolding — 2026-11-16
Everything in Sprint 0 exists and was run: git on `feature/project-scaffold`, server and client skeletons, 8 tables and 5 indexes, health endpoint (also reachable through the Vite proxy), and 2 passing tests. Decisions logged in `docs/SPEC.md §9`: D-10 (Vitest + supertest) and D-13 (keep Node 26, `engines` >= 20). Nothing from Sprint 1 or later was built.

### [Sprint 1 · Step 1.1] Register, login and the ticket check (backend) — 2026-11-16
**Built:** `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, and `middleware/auth.js`.
**Why this, why now:** FR-8.1 and NFR-3.1 say only logged-in admins may use admin features. We build the lock before the rooms, so every route added later can be protected from day one. NFR-3.3 says passwords must be stored hashed.
**How it works (simple terms):** Think of a cinema. *Register* is buying a membership: we keep a scrambled copy of your password (a **bcrypt hash**), never the password itself. bcrypt is deliberately slow (cost 12 = 4096 rounds of scrambling), so a thief with the table can't guess passwords quickly. *Login* checks your password against the scrambled copy and, if it matches, hands you a **JWT**: a signed ticket that says "this is admin X, valid for 8 hours". On every later request you show the ticket; `requireAuth` checks the signature (nobody can forge it without our `JWT_SECRET`) and the expiry, then writes the admin's id onto `req.adminId`. Details worth knowing: login gives the *same* message for "wrong password" and "no such email", and does a dummy password check for unknown emails so response time doesn't reveal which emails exist. Email is trimmed and lower-cased so `A@x.com` and `a@x.com` are the same account. Passwords must be 8-72 characters (D-14); 72 is bcrypt's own limit. All SQL uses `?` placeholders, so input can't turn into SQL.
**Files:** `server/routes/auth.js` - the three endpoints · `server/middleware/auth.js` - verifies the Bearer token, sets `req.adminId`, else 401.
**Try it:** with the server running: `curl -s -X POST localhost:3000/api/v1/auth/register -H 'Content-Type: application/json' -d '{"email":"me@example.com","password":"password123"}'`, then the same URL with `/login` to get a token, then `curl -H "Authorization: Bearer <token>" localhost:3000/api/v1/auth/me`.
**If asked in a viva:** Why a hash and not encryption? → A hash can't be reversed; encryption can, so a leaked key would expose every password. Why is the JWT payload only `{adminId}`? → Anything in a JWT is readable by anyone who holds it (it is signed, not secret), so keep it minimal. Why 401 for both wrong email and wrong password? → So attackers can't learn which emails are registered.

### [Sprint 1 · Step 1.2] Backend auth tests — 2026-11-16
**Built:** `server/tests/auth.test.js`, 14 tests (15 with the health test), all passing.
**Why this, why now:** Security code that is not tested is a guess. These tests prove each rule in the plan: hash stored (60 chars, cost 12), password never in a response, duplicate and invalid input rejected, wrong/unknown/expired/forged tokens get 401, and a SQL-injection attempt just fails to log in.
**How it works (simple terms):** supertest calls the app like a browser would. The tests use the real `dfua` database with throwaway emails (`test-auth-…@example.test`) and delete them afterwards, so nothing is left behind. `npm test` in `server/` now loads `.env` (via Node's `--env-file`) because the tests need the DB password and `JWT_SECRET`.
**Files:** `server/tests/auth.test.js` - the tests · `server/package.json` - `test` script now loads `.env`.
**Try it:** `cd server && npm test`.
**If asked in a viva:** How do you test an expired token without waiting 8 hours? → Sign one ourselves with a negative expiry (`expiresIn: -10`) using the same secret.

### [Sprint 1 · Step 1.3] Login screen, in-memory token, protected pages (frontend) — 2026-11-16
**Built:** A login/register page, an auth "context" that remembers who is logged in, an Axios interceptor that attaches the ticket, a protected-route wrapper, and a Log out button.
**Why this, why now:** FR-8.1 needs a way for admins to log in, and every admin page added in Sprints 2-7 sits behind this wrapper. NFR-3.1 is enforced by the server; the wrapper is the friendly front door on top of it.
**How it works (simple terms):** The JWT is kept in a plain JavaScript variable (`authToken` in `api/client.js`), **not** in localStorage. Why: localStorage can be read by any script on the page; a variable cannot be reached from outside. The cost: refreshing the page logs you out (a known limitation, listed for Sprint 8). An **interceptor** is a checkpoint every Axios request passes through; ours stamps `Authorization: Bearer <token>` on it if a token exists. The **AuthContext** is a shared box (`admin`, `login`, `logout`) any component can read. `ProtectedRoute` checks the box: empty → redirect to `/login` (remembering where you wanted to go); filled → show a top bar and the page. After *register* we log in straight away, so one click does both. The form has visible labels, and errors appear as text starting with "Error:" (not just red colour), as NFR-4.2 will ask of the respondent view too.
**Files:** `client/src/api/client.js` - Axios instance + token holder + interceptor · `client/src/api/auth.js` - register/login/me calls · `client/src/components/Auth/AuthContext.jsx` - who is logged in · `client/src/components/Auth/ProtectedRoute.jsx` - redirect + top bar · `client/src/components/Auth/Login.jsx` - login/register page · `client/src/App.jsx`, `client/src/main.jsx` - wiring.
**Try it:** run both servers (`npm run dev` in `server/` and `client/`), open http://localhost:5173/admin/forms. You land on login. Click "New here?", register, and you arrive at the "Your forms" placeholder with "Signed in as …" and a Log out button.
**If asked in a viva:** Why not hide pages only in the UI? → Anyone can call the API directly; so the server checks the token on every protected route, and the UI check is just convenience. Why keep the token in memory? → Safer against script injection (XSS), at the price of re-login on refresh.

### [Sprint 1 · Step 1.4] Client tests — 2026-11-16
**Built:** `client/src/tests/auth.test.jsx`, 4 tests (6 in total with the smoke test).
**Why this, why now:** They prove the front door rules: no login → redirected; public form page stays open; failed login shows an error as text; successful login lands where you were going and keeps nothing in localStorage; the interceptor adds the Bearer header only while a token is set.
**How it works (simple terms):** `jsdom` pretends to be a browser inside the test, and Testing Library clicks and types like a user. The API calls are replaced by fakes (`vi.mock`), so these tests check the screens only; the server rules are tested in `server/tests/auth.test.js`. Dev-only packages added (D-15): `jsdom`, `@testing-library/react`, and its required partner `@testing-library/dom`.
**Files:** `client/src/tests/auth.test.jsx` - the tests.
**Try it:** `cd client && npm test`.
**If asked in a viva:** Why mock the API in UI tests? → To test one thing at a time and keep tests fast and independent of the database.

### [Sprint 1 · Summary] Admin authentication — 2026-11-16
Built and run: register, login, `/auth/me`, JWT middleware, login page, protected routes. Tests: server 15 passing, client 6 passing. Checked live: register → login → `/auth/me` works; no token and garbage token give 401; `admins.password_hash` is a 60-character bcrypt hash (`$2b$12$…`, cost 12). Decisions logged: D-14 (password 8-72 characters), D-15 (jsdom + Testing Library, dev-only). Known limitations (for the final report): refresh logs you out (in-memory token); a token that expires mid-session is only noticed on the next request, which then gets 401. Nothing from Sprint 2 was built.

### [Sprint 2 · Step 2.1] Form API and the ownership check — 2026-11-16
**Built:** Six admin endpoints under `/api/v1/forms` (list, create, get, update, publish, unpublish) and `middleware/ownership.js`.
**Why this, why now:** FR-1.1 to FR-1.4 need forms to be created, edited, published and unpublished before any respondent or event exists. FR-8.2 says admins see only their own forms, so the ownership rule is built together with the routes, not added later.
**How it works (simple terms):** A form is a row in `forms`; its fields are rows in `fields`. Saving both in **one transaction** means "all or nothing": if the third field fails, the form and first two fields are undone too (like a bank transfer: both sides happen or neither). The **ownership middleware** is the key rule: it looks up the form by the id in the URL *and* the logged-in admin's id in one query. No match means 404, for "not yours" and "doesn't exist" alike (D-16), so nobody can probe which ids exist. The server re-checks every field (type must be one of five, label required, dropdown needs 2+ different options, file size 0-25 MB) and stores a *clean copy* with defaults filled in (file size defaults to 5 MB), because it never trusts the browser. Editing (`PUT`) keeps the id of any field sent back with its id, adds new fields, and deletes missing ones. This matters because later, events and answers point at field ids: replacing all fields with new ids would orphan them. If a removed field already has events, the database refuses and we reply 409 and undo the whole edit (D-17). **Publish** makes an unguessable link: 12 random bytes written as 16 URL-safe characters (96 bits of randomness), created once and reused if you republish. Publishing an empty form is refused.
**Files:** `server/routes/forms.js` - the six endpoints and field validation · `server/middleware/ownership.js` - "is this your form?" (added file, serves FR-8.2) · `docs/SPEC.md` §9 - D-8, D-16, D-17 logged.
**Try it:** log in to get a token (see Sprint 1), then `curl -s -X POST localhost:3000/api/v1/forms -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"title":"Test","fields":[{"field_type":"text","label":"Name"}]}'`, then `curl -s -H "Authorization: Bearer $TOKEN" localhost:3000/api/v1/forms`.
**If asked in a viva:** How do you stop admin B editing admin A's form? → The ownership middleware compares the form's `admin_id` with the id inside the verified JWT, on the server, before any other query; the UI is not trusted. Why 404 and not 403? → 403 would confirm that the form exists. Why a transaction? → So a form never exists half-saved.

### [Sprint 2 · Step 2.2] Upload middleware — 2026-11-16
**Built:** `middleware/upload.js`: `makeUpload(maxMB)` returns Multer middleware that saves one file and rejects anything over the size limit with HTTP 400. It is not attached to a route yet.
**Why this, why now:** FR-1.2 includes "max file size" and the SRS requires Multer, so the building block is made with the form rules. The actual upload endpoint is open decision D-1 (due in Sprint 3), so nothing is exposed yet.
**How it works (simple terms):** Multer is the part of Express that understands file uploads. We tell it the size limit (taken from the field's `maxFileSizeMB` setting) and where to put files (`server/uploads/`, ignored by git). Files get a random UUID name, never the visitor's own name, so a name like `../../evil` cannot escape the folder. Multer's too-big error is turned into a friendly 400.
**Files:** `server/middleware/upload.js` - the middleware · `server/tests/upload.test.js` - small file stored under a random name; 2 MB file against a 1 MB limit gives 400.
**Try it:** `cd server && npm test -- upload`.
**If asked in a viva:** Why a random file name? → The user's name is untrusted input and could point outside the upload folder.

### [Sprint 2 · Step 2.3] Backend tests for forms — 2026-11-16
**Built:** `server/tests/forms.test.js` (21 tests). With the upload tests, the server now has 38 passing tests.
**Why this, why now:** They prove FR-8.2 and the form rules, which the plan marks as mandatory: CRUD works, nine kinds of bad input are rejected and save nothing, edits keep field ids, an edit that would delete a field with events is refused and fully undone, and **admin B gets 404 on every attempt to read, edit, publish or unpublish admin A's form, and A's form is unchanged afterwards.**
**How it works (simple terms):** Two throwaway admins (A and B) are created, forms are made as A, and B tries to interfere. To make sure this test is real, we broke the ownership query on purpose (removed the admin check): the test failed, then we restored the code and it passed again. This is called checking that a test can fail. Everything the tests create is deleted afterwards (children before parents, because of foreign keys).
**Files:** `server/tests/forms.test.js` - the tests.
**Try it:** `cd server && npm test`.
**If asked in a viva:** How do you know your ownership test works? → We removed the check and saw it fail.

### [Sprint 2 · Step 2.4] Form Builder screens — 2026-11-16
**Built:** The form list page and the builder page, plus helper code for the builder.
**Why this, why now:** The API from step 2.1 is only useful to a non-coder if there are screens for it (FR-1.1 to FR-1.4, NFR-4.1). The screens come right after the API, so each button can call a finished endpoint.
**How it works (simple terms):** *List page:* a table of your forms with the status in words (Draft / Published / Unpublished, not just colour), and actions that depend on status: Edit, Publish or Unpublish, Copy link, Dashboard. *Builder page:* give the form a title, click "+ Short text", "+ Email", "+ Number", "+ Dropdown" or "+ File upload", and each new field already has a sensible label (and a dropdown already has two choices), so a form can be published straight away. Each field card has its own settings (required tick, format check for text, choices for dropdowns, max MB for files). **Reordering works two ways (D-8):** drag a card onto another (the browser's own drag-and-drop, no library), or press ▲ / ▼, which also works from the keyboard. **Publish is one click** after the last field: it saves the form, publishes it, and shows the link in a box with a "Copy link" button. The `formModel.js` helper turns the editor's easy shape (dropdown choices as lines of text) into the API shape and back, and keeps each existing field's server id so edits don't recreate fields. The screens don't repeat the server's rules; if a rule is broken the server's message (e.g. "Field 2: label is required") is shown as text.
**Files:** `client/src/api/forms.js` - Axios calls for the six endpoints · `client/src/components/FormBuilder/FormList.jsx` - list page · `FormEditor.jsx` - builder page · `FieldEditor.jsx` - one field's card · `formModel.js` - defaults, conversion, reorder · (`/admin/forms/new/edit` is the address for a new form).
**Try it:** run both servers, log in, click "New form", add 2-3 fields, drag one, click Publish, copy the link, then go back to the list and click Unpublish.
**If asked in a viva:** Why does the client not duplicate the server's validation? → The server must check anyway (never trust the browser), so showing its message avoids two copies of the rules drifting apart. How is drag-and-drop made accessible? → The ▲/▼ buttons do the same job from the keyboard.

### [Sprint 2 · Step 2.5] Client tests for the builder — 2026-11-16
**Built:** `client/src/tests/formModel.test.js` and `formBuilder.test.jsx` (16 new tests; client total 22).
**Why this, why now:** They check what the admin sees: status shown as words, correct actions per status, fields added with ready-to-use labels, delete, reorder by buttons *and* by drag, the exact data sent when saving, the one-click publish showing the link (NFR-4.1), the server's error shown as text, and that an existing form keeps its field ids when re-saved.
**How it works (simple terms):** Same method as Sprint 1: a pretend browser (jsdom) and a fake API. The pure helper functions are tested separately with plain input and output, which is the quickest kind of test.
**Files:** the two test files above.
**Try it:** `cd client && npm test`.
**If asked in a viva:** What did you not test automatically? → Real clipboard copy and a real mouse drag in a real browser; those are checked by hand (steps in the sprint summary).

### [Sprint 2 · Summary] Form management API + Form Builder — 2026-11-16
Built and run: six form endpoints with an ownership check, Multer upload middleware (not yet on a route), form list and builder screens. Tests: server 38 passing, client 22 passing. Checked against the live servers with two admins: create a 5-field form, publish (16-character link), unpublish; admin B got **404** when reading, editing or unpublishing A's form, and B's own list was empty; no token gave 401. The database holds the fields in order with the dropdown options and file limit stored as JSON. We also broke the ownership query on purpose to confirm its test fails. Decisions: D-8 and D-16 confirmed; **D-17 (applied, please confirm)** records the choices the SRS leaves open: edits keep field ids, a field with recorded data cannot be deleted (409), dropdown needs 2+ options, max file 25 MB, max 50 fields, republishing keeps the same link. Not done yet because it needs a person: the stopwatch test for NFR-4.1 (a non-coder builds and publishes in under 10 minutes) and a real-browser click-through. Nothing from Sprint 3 was built.

### [Sprint 3 · Step 3.1] Respondent API: public form, sessions, upload, submit — 2026-11-16
**Built:** `GET /forms/:shareLink/public`, `POST /sessions`, `POST /forms/:formId/upload`, `POST /forms/:formId/submit` (no login needed), plus `routes/sessions.js`.
**Why this, why now:** FR-2.1 to FR-2.3 and FR-4.1: a respondent must be able to open a published form and submit it, and everything must be stored, before the tracker (Sprint 4) has anything to watch. Decisions D-1, D-4, D-11, D-18 were confirmed with the SPEC defaults.
**How it works (simple terms):** The *public form* endpoint only answers for **published** forms and only returns the title and fields, never who owns it. A *session* is one visit: the server makes an id and stores a **hash** of the visitor's IP address (the address is mixed with a secret salt and scrambled with SHA-256, so we can tell visits apart but can never read the address back; NFR-3.2). *Upload* stores a file under the name `<field id>-<random id>`, so a file reference can only be used for the field it was uploaded to. *Submit* is the careful one: the server re-checks every rule itself (required, email, number, dropdown option, file reference exists), because a browser can be bypassed. All bad fields are reported together as `fieldErrors`. If everything passes, one **transaction** saves the submission, the answers, marks the session `submitted`, and writes the `form_submitted` event (D-4). The session row is **locked** (`FOR UPDATE`) while this happens, so two quick clicks cannot both succeed: one gets 201, the other 409 (we test this with two simultaneous requests). An unpublished form behaves as if it didn't exist (404), so unpublishing really switches the link off.
**Bug found and fixed:** the upload folder path was built with `new URL(...).pathname`, which turns the space in "My projects" into `%20`, so files were silently saved to a stray folder outside the project. `fileURLToPath` fixes it, a test now guards it, and the stray folder was removed. Lesson: tests that use the same wrong path for writing and reading can pass while the code is wrong, so check where files really land.
**Files:** `server/routes/forms.js` - public, upload, submit added · `server/routes/sessions.js` - start a session (added file, serves FR-4.1) · `server/middleware/upload.js` - file name prefix, path fix · `server/app.js` - mounts `/sessions` · `server/tests/fill.test.js` - 20 tests.
**Try it:** `cd server && npm test -- fill`.
**If asked in a viva:** Why check again on the server if the browser already checks? → Browser checks are for helping the person; only server checks can be trusted. Why hash the IP? → We need "same visitor?" but not "who?"; a salted hash gives the first without the second. How do you stop a double submit? → The session row is locked in a transaction and its status is checked before saving; the second request sees `submitted` and gets 409.

### [Sprint 3 · Step 3.2] The respondent's form page — 2026-11-16
**Built:** The page at `/f/:shareLink`: privacy notice, a labelled input for every field, live validation messages, file upload, submit, thank-you page, and a clear "not available" page.
**Why this, why now:** FR-2.1/2.2 (render and validate), NFR-4.2 (accessible), NFR-7.1 (privacy notice). It is built as a plain working form first, so in Sprint 4 any tracking bug can be told apart from a form bug.
**How it works (simple terms):** The page asks the server for the form, then starts a session. Every input has a visible label (and "(required)" written in words); when a check fails, a message is shown as text starting with "Error:", linked to its input with `aria-describedby` (so a screen reader reads it) and the input gets `aria-invalid`. The first check happens when you leave a field; after that, the message updates as you type, so it disappears the moment you fix it. On Submit with problems, nothing is sent and the cursor jumps to the first problem field (good for keyboard users). With no problems, files are uploaded first (their references are collected), then the answers are sent with the session id. If the server disagrees, its per-field messages are shown. React's dev mode runs effects twice, so a "cancelled" flag makes sure only one session is started. Only native controls are used (`input`, `select`, `button`), so Tab, Enter and Space work with no extra code.
**Files:** `client/src/components/FormFill/FormFill.jsx` - the page · `client/src/components/FormFill/validate.js` - the checks (plain function) · `client/src/api/forms.js` - public calls added.
**Try it:** publish a form in the builder, open its link in a private window, submit with a bad email to see the message, then fix it and submit.
**If asked in a viva:** How is the form accessible? → Visible labels, text errors linked to inputs, required in words, focus moved to the first error, native controls, privacy notice as text. Why show errors only after blur at first? → Showing "invalid email" while someone is still typing the first letter is annoying.

### [Sprint 3 · Step 3.3] Tests and measurements — 2026-11-16
**Built:** 20 server tests (`fill.test.js`) and 14 client tests (`validate.test.js`, `formFill.test.jsx`).
**Why this, why now:** The plan requires: invalid email/number/required/oversize rejected on the server, double submit blocked, unpublished form unreachable, keyboard use works.
**How it works (simple terms):** Server tests walk the whole journey against the real database; client tests use a fake API. "Keyboard-only" is checked structurally in jsdom (real native controls, none removed from tab order, a real submit button), because jsdom cannot press Tab; a real-browser check is listed for Sprint 8.
**NFR-1.1 measurement (local network, 5 runs):** the form page HTML answered in 3-26 ms (first run slower) and the public form data in 3-21 ms (typically about 3 ms). The app's JavaScript is about 107 KB compressed, so on local network the page is far below the 2 s target; real browser render time on broadband is still to be confirmed in Sprint 8.
**Files:** the test files above.
**Try it:** `cd server && npm test` and `cd client && npm test`.
**If asked in a viva:** What did you measure for NFR-1.1 and what is missing? → Server response times and bundle size; the missing piece is a stopwatch in a real browser.

### [Sprint 3 · Summary] Respondent form-fill, sessions, submissions — 2026-11-16
Built and run end to end through the proxy: published form opens without login and exposes only `fields, form_id, title`; bad input gives per-field messages; oversize upload gives 400; a good submit stores one `submissions` row, the answers (blank optional fields are not stored), a session with `status=submitted`, `ended_at` set and a 64-character `ip_hash`, and exactly one `form_submitted` event; a second submit gives 409; after unpublishing, the public page and new sessions give 404. Tests: server 59, client 36, all passing. Upload path bug fixed (see 3.1). Decisions D-1, D-4, D-11 confirmed (SPEC defaults) and D-18 applied. Nothing from Sprint 4 was built (no tracker yet).

### [Sprint 4 · Step 4.1] Event ingest API (`POST /events/batch`) — 2026-11-16
**Built:** The endpoint that receives batches of events from the tracker, validates them, answers **202** at once, and saves them in the background. Also: the database connection now runs in UTC, and `/submit` accepts a visit that was marked abandoned.
**Why this, why now:** FR-3.3/3.4, FR-4.1 and NFR-2.1/3.2/6.1. The tracker (4.2) needs somewhere to send events, so the receiving end is built and tested first.
**How it works (simple terms):** Think of a post-room clerk. A parcel (batch) arrives; the clerk checks it is well-formed (max 100 events, known event types, believable times, real session, field belongs to that form), signs for it immediately (202) so the courier can leave, and files it afterwards. If any one event in a batch is bad, the whole batch is refused (400), so the sender knows to drop it instead of retrying forever. Key safety rules: **(1) Idempotent:** each event has an id made by the browser; filing the same event twice does nothing (`ON DUPLICATE KEY`), so a retry can't double-count. **(2) No typed text (NFR-3.2):** metadata goes through an **allowlist**: only `chars` (a number), and short lowercase codes `rule`/`reason` survive; everything else is thrown away. An allowlist is safer than a blocklist because you can't forget a bad key you never thought of. **(3)** Clients can't send `form_submitted`; only the server writes it (D-4). **(4)** If the database write fails, it is logged, retried once, and the server keeps running. The saving step is one small function (`enqueue`), so a real queue can replace it later without touching anything else (NFR-6.1). **(5)** `form_abandoned` only changes a session that is still `active`. Because a hidden tab is reported as "abandoned" but the person may come back, `/submit` now accepts an abandoned visit and turns it into `submitted`. **(6) UTC:** every database connection runs `SET time_zone='+00:00'` and the pool reads/writes dates as UTC, so "now" and stored times agree whatever the computer's time zone.
**Files:** `server/routes/events.js` - validation, allowlist, background save · `server/db/connection.js` - UTC · `server/routes/forms.js` - submit allows abandoned visits · `server/tests/events.test.js` - 20 tests.
**Try it:** `cd server && npm test -- events`.
**If asked in a viva:** Why reply 202 before saving? → So the browser never waits for the database (typing stays fast); the cost is a tiny window where an acknowledged batch could be lost if the server dies before saving (listed as a known limitation). Why event ids? → A retry after a network error re-sends the same ids, so nothing is counted twice. Why an allowlist? → It guarantees typed text can't reach the table even if the browser code has a bug.

### [Sprint 4 · Step 4.2] The event tracker (`eventTracker.js`) — 2026-11-16
**Built:** The framework-free module that records field events in the browser, batches them every 500 ms, keeps them safe offline, and reports abandonment. FormFill starts and stops it in one `useEffect`.
**Why this, why now:** FR-3.1 to 3.4, NFR-1.3, NFR-2.2, NFR-3.2, NFR-5.1. It needs the working form from Sprint 3 to attach to, and it produces the data that Sprints 5-7 turn into numbers.
**How it works (simple terms):** It is a CCTV that notes *which desk* you stood at and *for how long*, never *what you wrote*. **Listening:** one set of listeners on the whole form (called event delegation) notices focus, blur and typing on any element with `data-field-id`. Each handler only drops a small note on a list; no network, no waiting, so typing isn't slowed (measured: about 16 microseconds per keystroke added, against a 50 millisecond limit). **Event meanings (SPEC §10):** `focus`/`blur` = field gained/lost the cursor; `input` = value changed (only the *length* is noted, at most once per 250 ms per field); `error` = the page marked the field `aria-invalid="true"` (a MutationObserver watches that attribute, so FormFill never handles events itself); `field_completed` = left a non-empty field that is not invalid; `correction` = edited a field that had an error or was completed (once per edit episode); `form_opened` = the visit began. **Sending:** every 500 ms, if the list isn't empty, up to 100 notes go in one request; pressing Submit flushes at once. **Offline / failure:** notes stay on the list and are copied to localStorage; they are retried on the next tick, when the browser says "online", or on the next visit. 4xx replies mean "never accepted", so that batch is dropped instead of retried forever. **Leaving:** when the page is closed or the tab hidden, a `form_abandoned` event (with the last field reached) is sent with `sendBeacon`, the only method that survives closing. After the form is submitted, `stop()` is called, so no abandonment is reported. The module imports nothing at all, so it cannot depend on React (a test checks this).
**Files:** `client/src/tracker/eventTracker.js` - the tracker · `client/src/components/FormFill/FormFill.jsx` - one `useEffect` starts/stops it, and inputs carry `data-field-id`.
**Try it:** open a published form, fill a field wrongly, fix it, close the tab; then in Workbench: `SELECT event_type, metadata FROM events ORDER BY timestamp;`.
**If asked in a viva:** How do you avoid recording passwords? → The tracker only ever reads the *length* of a value; the server also throws away any metadata not on the allowlist. What if the network drops? → Events wait in memory and localStorage and are re-sent with the same ids. Why sendBeacon? → Normal requests are cancelled when a page closes; a beacon is handed to the browser to finish.

### [Sprint 4 · Step 4.3] Tests and the live run — 2026-11-16
**Built:** 23 tracker tests (fake page + fake clock), 1 latency test, 2 FormFill hand-off tests; 20 server tests for the endpoint.
**Why this, why now:** The plan asks for: event order, 500 ms timing, batches of at most 100, localStorage queue and replay, no typed text in any payload, 202 / bad event / wrong session handling, and latency.
**How it works (simple terms):** A "fake clock" lets tests jump 500 ms instantly. A fake `fetch` can succeed, fail or throw, to test retries. A fake page (jsdom) lets tests focus, type and blur. **Live run:** I ran the *real* tracker code in a simulated page against the real server and database for three visits. (1) Fill, make an email error, fix it, close tab: the session became `abandoned`, with `error` then `correction` then `field_completed` and the last field recorded. (2) Fill and submit: the server wrote `form_submitted`, and nothing was reported as abandoned afterwards. (3) Network down for ~2 seconds mid-fill: 3 sends failed, all 9 events stayed safe in localStorage, and after reconnect all 9 arrived: **none lost, none duplicated**. A query over all `events` found no typed text or email address.
**NFR-1.3 result:** with the tracker on, typing costs about 24 µs per key versus 8 µs off, so about 16 µs added; the requirement allows 50 000 µs.
**Not done by machine:** a real mouse-and-keyboard run in a real browser with DevTools "Offline" (listed for Sprint 8).
**Files:** `client/src/tests/eventTracker.test.js`, `trackerLatency.test.js`, `formFill.test.jsx`, `server/tests/events.test.js`.
**Try it:** `cd client && npm test`, `cd server && npm test`.
**If asked in a viva:** How can you test a 500 ms timer without waiting? → A fake clock that can be moved forward in code.

### [Sprint 4 · Summary] Event tracker + event ingest — 2026-11-16
Built and run: ingest endpoint, tracker, FormFill hand-off. Tests: server 79, client 62, all passing. Live: three simulated visits stored the right event sequences; abandonment, submission and offline recovery all behaved. Decisions D-5, D-9 confirmed (SPEC defaults); D-19 applied (design details, please confirm). Known limitations for the final report: (a) 202-before-insert means a batch acknowledged just before a server crash can be lost; (b) events that share the same millisecond have no guaranteed order, which Sprint 5 must tolerate; (c) two tabs share one localStorage queue, so duplicates are possible but are removed by event id; (d) localStorage is capped at 1000 events. Nothing from Sprint 5 was built.

### [Sprint 5 · Step 5.1] Synthetic demo data (`scripts/seed.js`) — 2026-11-16
**Built:** `npm run seed` makes a demo admin (`demo@example.com` / `demo-password-123`), a demo form "Demo: Job Application" with 6 fields, and thousands of made-up visits with realistic events. `--sessions N` sets the size, `--reset` replaces the old demo form.
**Why this, why now:** The numbers in Sprints 5-7 need data to be meaningful, and the SRS says test data must be synthetic (never real people). It also lets us check speed on the 5,000-session target (NFR-1.2).
**How it works (simple terms):** For each fake visit the script plays a short story: the person arrives, moves from field to field, types a bit, sometimes makes an error and fixes it, and sometimes gives up. Each field has its own "personality": **Resume Upload** is the hard one (about 28% give up there, 38% make an error) and **Cover Letter** is the slow one (about 45 seconds). A *seeded* random generator means the same seed always gives the same data, so tests can rely on it. About 1 abandoned visit in 25 is turned into a stale "still active" one, to exercise the 30-minute rule.
**Files:** `server/scripts/seed.js` - the generator (`seedDemo`) and the command · `server/package.json` - `seed` script · `server/tests/seed.test.js` - 6 tests.
**Try it:** `cd server && npm run seed -- --reset`, then log in as the demo admin.
**If asked in a viva:** Why fake data? → Real respondents' behaviour is personal data, and a demo needs a known, repeatable shape. Why a seeded generator? → Repeatable: a failing test can be re-run with the same data.

### [Sprint 5 · Step 5.2] The analytics engine (`modules/analyticsEngine.js`) — 2026-11-16
**Built:** Three functions: `getSummary` (views, completions, abandonments, completion rate), `getFunnel` (how many reached each field and where they left), `getFieldMetrics` (average time, error rate, correction rate, abandonment rate per field). Each takes a date range.
**Why this, why now:** FR-5.1 to 5.3. Recommendations (Sprint 6) and the dashboard (Sprint 7) both just read these numbers, so they must be right and tested first.
**How it works (simple terms):** It is a **pure** module: the database connection is handed in, and plain objects come out; it never touches Express (NFR-5.1; a test checks this). Think of an accountant who is given the ledger and returns totals, and knows nothing about the shop. *How a number is made:* one query fetches the focus/blur/error/correction events of the sessions in the date range; then the code walks through each session once. **Time on a field** = the gap between a `focus` and the `blur` right after it, summed over repeat visits, averaged over sessions; a focus with no blur is ignored. **Error rate** = sessions with an error on the field ÷ sessions that focused it (an error on a field the person never visited, like "required" flagged on submit, is not counted, so a rate can never pass 100%). **Where someone left** = the last field they focused before leaving. A visit still "active" after 30 minutes counts as abandoned; one under 30 minutes is "in progress". Any division by zero gives 0, never NaN. These choices are recorded in `SPEC.md` D-20.
**Tests first, by hand:** the plan asks for unit tests with hand-calculated fixtures. I made 8 tiny sessions (a table of them is at the top of `analyticsEngine.test.js`), worked out every number on paper, then ran the engine. They included the awkward cases: zero sessions, one session, a session outside the range, focus without blur, out-of-order filling, a submit that skipped a field, and a stale session. To prove the tests can fail, I broke the engine twice on purpose (dropped the "must have focused" rule; changed 30 minutes to 300) and the right tests failed; then I restored it.
**A design change worth knowing:** my first version used SQL "window functions" and was slow (4-6 s for 5,000 sessions) because MySQL sorted and copied about 200,000 rows several times. I measured it, found the cause, and rewrote it to fetch the rows once and count in JavaScript. All the hand-calculated tests passed unchanged, and it became about 6 times faster. Lesson: measure before optimising, and keep the tests fixed while you change the inside.
**Files:** `server/modules/analyticsEngine.js` - the engine · `server/tests/analyticsEngine.test.js` - 18 tests · `server/tests/helpers/analyticsFixture.js` - the hand-calculated data.
**Try it:** `cd server && npm test -- analyticsEngine`.
**If asked in a viva:** Why is the engine "pure"? → So it can be tested without a web server and reused by the recommendation engine. How is abandonment defined? → A visit that ended without submitting; where it happened is the last field the person had focused. What if there are no sessions? → Every number is 0, never a divide-by-zero.

### [Sprint 5 · Step 5.3] Analytics endpoints — 2026-11-16
**Built:** `GET /analytics/:formId/summary`, `/funnel`, `/fields`, each with optional `?from=&to=`.
**Why this, why now:** FR-5.x over HTTP, FR-6.2 (date range), FR-8.1/8.2 (only logged-in owners).
**How it works (simple terms):** The route file is a front desk: it checks you are logged in, checks the form is yours (404 otherwise, D-16), checks the dates, and hands the form id to the engine. Dates may be `2026-11-10` or a full time like `2026-11-10T09:30:00Z`; a date-only `to` means the end of that day, so `from=to=2026-11-10` shows one whole day. Bad dates get a 400. A real bug was found by a test here: JavaScript quietly turns `2026-02-31` into March 3, so the route now checks the day really exists.
**Files:** `server/routes/analytics.js` - the three endpoints · `server/tests/analytics.test.js` - 19 tests (401, 404 for another admin's form, response shapes exactly as SPEC §6, date ranges, bad dates).
**Try it:** `curl -H "Authorization: Bearer $TOKEN" "localhost:3000/api/v1/analytics/<formId>/summary?from=2026-11-01"`.
**If asked in a viva:** How do you stop one admin reading another's analytics? → The ownership middleware runs before the engine; it looks the form up by id and by the logged-in admin's id.

### [Sprint 5 · Step 5.4] Speed check on 5,000 sessions (NFR-1.2) — 2026-11-16
**Result:** on the seeded form (5,000 sessions, 211,805 events) all three endpoints together take **about 0.8-1.0 s** (summary 0.02 s, funnel 0.25 s, fields 0.49 s), against the 5 s limit. The first (SQL window-function) version took about 6 s, which is why it was rewritten. The numbers also tell the SRS story: Resume Upload loses 28% of the people who reach it (1,325 of 4,790), Cover Letter averages 44.9 s, overall completion is 64.9%.
**Index note:** the main query reads the form's events through the existing `idx_events_form_field` / `idx_events_session_ts` indexes. No new index was needed, so the fixed 8-table, 5-index schema is unchanged.
**Not covered:** this timing is the server only; drawing the charts in a browser is measured in Sprint 7.

### [Sprint 5 · Summary] Analytics engine — 2026-11-16
Built: seed script, analytics engine (pure), three protected endpoints with date ranges. Tests: server 123 (stable over repeated runs), client 62. Also fixed along the way: the server test files now run one after another (`vitest.config.js`) because they share one real database and their cleanup deletes could deadlock. Decisions D-2, D-3 confirmed (SPEC defaults); D-20 applied (formula refinements, please confirm). Nothing from Sprint 6 was built.

### [Sprint 6 · Step 6.1] The cut-off numbers (`config/thresholds.js`) — 2026-11-16
**Built:** One file holding every number the advice depends on, with optional environment overrides.
**Why this, why now:** FR-7.1 says the threshold must be *configurable*. Putting the numbers in one named place means nobody has to hunt through the code, and the demo can show "change a number, change the advice" (decision D-7).
**How it works (simple terms):** Each metric (abandonment, errors, corrections, time) has three lines: **Low**, **Medium**, **High**. A field is flagged when its number is *at or above* a line. Medium and High come from the SPEC (e.g. abandonment 15% / 30%, errors 20% / 40%, time 20 s / 40 s); I added Low lines and a correction rule (D-21), because FR-7.2 needs three priorities. A field must also be reached by at least 5 sessions before it is judged. To change a number without editing code: set an environment variable such as `THRESHOLD_ABANDONMENT_HIGH=0.25`. A nonsense value (like `oops`, or Low higher than High) stops the server at start-up with a clear message, instead of quietly giving odd advice.
**Files:** `server/config/thresholds.js` - the numbers and `loadThresholds` · `server/tests/thresholds.test.js` - 5 tests · `.env.example` - the optional overrides, commented.
**If asked in a viva:** Why constants in a file rather than the database? → The SRS only asks for configurable thresholds; a file plus environment variables is the simplest thing that is configurable, and it needs no extra table (the schema is fixed at 8 tables).

### [Sprint 6 · Step 6.2] The recommendation engine (`modules/recommendEngine.js`) — 2026-11-16
**Built:** `flagFields` (the rules), `buildRecommendations` (fetch the numbers, apply the rules) and `saveRecommendations` (store the latest list).
**Why this, why now:** FR-7.1 and FR-7.2. It is a thin layer on top of the numbers from Sprint 5, and the dashboard (Sprint 7) just displays its output.
**How it works (simple terms):** Think of a doctor's checklist, not a crystal ball: **five fixed rules, no machine learning** (the SRS forbids it). (1) Many people **leave at** this field: simplify it or make it optional. (2) Many people leave **right before** this field: simplify this field (this is the SRS's own example). (3) Many errors: clarify the label, add an example. (4) Many corrections: add hints or format masks. (5) Slow: split, shorten, add help. Every recommendation's *reason* quotes the real number ("35% of the sessions that reached 'Resume Upload' left the form there."), so an admin can see why. A field can get several recommendations (one per rule hit). They are sorted High, then Medium, then Low; ties go to abandonment first. Two careful details: **Rule 2** only fires when the *previous* field looks fine by itself (few errors, not slow); otherwise that field is the likelier cause, and Rule 1 already reports it. And a field reached by fewer than 5 sessions is **not judged**; it gets one Low note, "Only 3 sessions reached 'F2' so far", which is how the report says "too little data". Saving: the list stored for a form is always the *latest run* (D-12). Old rows are deleted and new ones inserted in one transaction, so a failure never leaves half a list; a test proves a failed save keeps the old list.
**Tests first:** the unit tests were written before the engine: each rule at its exact boundary (`≥`), sorting and ties, the minimum-sessions guard, the SRS example, and configurable thresholds. Then two deliberate bugs (`≥` changed to `>`; Rule 2's guard removed) made the right tests fail, so the tests do guard those rules.
**Files:** `server/modules/recommendEngine.js` · `server/tests/recommendEngine.test.js` - 19 pure tests (no database) · `server/tests/recommend.test.js` - 8 tests against the hand-calculated fixture and the endpoint.
**Try it:** `cd server && npm test -- recommend`.
**If asked in a viva:** Where does a recommendation come from? → A fixed rule compares one measured number with a configured line; there is no learning. Why is the engine separate from analytics? → NFR-5.1: each can change independently; the rules can be rewritten without touching how metrics are computed. What stops advice from being based on 2 people? → The 5-session minimum.

### [Sprint 6 · Step 6.3] The endpoint and the demo result — 2026-11-16
**Built:** `GET /analytics/:formId/recommendations` (login + own form + optional date range, like the other analytics endpoints).
**Why this, why now:** FR-7.2 over HTTP, ready for the dashboard.
**How it works (simple terms):** It runs the engine for the chosen dates, replaces the form's saved list, and returns it (priority in lower case: `high`, `medium`, `low`). Bad dates give a 400 and do not touch the saved list.
**Demo data note:** the seed's "hard field" give-up chance was raised from 28% to 34% (synthetic data only, not a threshold), because 28% sat just under the 30% High line and the demo story (people abandon at Resume Upload) should show as High. **Result on 5,000 demo sessions** (0.57 s): HIGH Resume Upload (35% left there); HIGH Cover Letter (45.0 s average); MEDIUM Resume Upload errors (39%) and corrections (23%); LOW Email errors (12%), Phone errors (14%), Resume Upload time (15.9 s). The table holds those 7 rows. **Acceptance shown live:** starting the server with `THRESHOLD_ABANDONMENT_HIGH=0.40` turns the Resume Upload abandonment from HIGH into MEDIUM; `THRESHOLD_ABANDONMENT_HIGH=oops` stops the server with a clear message; another admin gets 404; `grep` shows the two engine files import only Node's `crypto`, the config, and each other.
**Files:** `server/routes/analytics.js` - the new route · `scripts/seed.js` - 34%.
**Try it:** log in as `demo@example.com`, then `curl -H "Authorization: Bearer $TOKEN" localhost:3000/api/v1/analytics/<formId>/recommendations`.
**If asked in a viva:** Why replace the saved rows instead of adding? → The table should describe the form *now*; old advice about old data would mislead.

### [Sprint 6 · Summary] Recommendation engine — 2026-11-16
Built and run: thresholds config, five-rule engine, endpoint with saving. Tests: server 155 (stable), client 62. A tooling note: reading the SRS PDF needed `poppler` (a command-line PDF reader, installed with Homebrew; not a project dependency). The PDF confirmed the rule wording and that the abandonment point is "the last field reached", matching D-20. Decisions D-7, D-12 confirmed (SPEC defaults); D-21 applied (Low tier, correction tier, Rule 2 guard, minimum-sessions note; please confirm). Nothing from Sprint 7 was built.

### [Sprint 7 · Step 7.1] Choosing and checking the colours — 2026-11-16
**Built:** The colour rules for the dashboard (`dashboard.css`), checked with a validator before any chart was drawn.
**Why this, why now:** FR-6.1 asks for charts; a chart that colour-blind readers cannot read is a broken chart (NFR-4.2 spirit). Colour is decided *last*, after the chart type, and it is **computed, not eyeballed**.
**How it works (simple terms):** Colours have jobs. The **donut** needs colours that mean "different things" (categories): I used a fixed order of 7 hues plus a grey "Other", never cycled, so a field keeps its colour. The **funnel** needs colours that mean "first to last" (an ordered ramp): one blue getting darker. A script measures whether neighbouring colours can be told apart, including for colour-blind viewers (protan/tritan), whether they are bright enough against the card, and whether ramp steps are far enough apart. Results: the categorical set passes in light and dark mode; three light-mode hues (aqua, yellow, magenta) are a bit pale against the card, which the rules answer with a **must-have**: visible labels and a table view, and both are built in. My first funnel ramp (6 close blues) **failed** ("steps too close"); I switched to 5 well-spaced steps, which pass in both modes; with more than 5 fields, neighbouring stages share a step and every bar is labelled anyway. Dark mode uses its own steps (not an automatic flip).
**Files:** `client/src/components/Dashboard/dashboard.css` - colour roles for light and dark, card, table, badge styles.
**If asked in a viva:** Why not just pick nice colours? → About 8% of men have some colour blindness; a script can check that two colours stay distinguishable, and I cannot see that by eye. Why is there always a table alternative? → For people who cannot use the colours, and for reading exact numbers.

### [Sprint 7 · Step 7.2] The dashboard page and its charts — 2026-11-16
**Built:** `Dashboard.jsx` (the page), `DateRangeFilter.jsx`, `SummaryCards.jsx`, `FunnelPanel.jsx`, `AbandonmentDonut.jsx`, `TimeBarChart.jsx`, `FieldTable.jsx`, `Recommendations.jsx`, `ChartCard.jsx`, `dashboardData.js`, and `api/analytics.js`. The route `/admin/forms/:id/dashboard` now opens it (the "Dashboard" link in the form list already pointed there).
**Why this, why now:** FR-6.1 (funnel, donut, field table, bar chart), FR-6.2 (date filter), FR-7.2 (recommendations shown). All the numbers were finished and tested in Sprints 5-6, so this sprint is only drawing: if a number looks wrong, the cause is in an earlier sprint, not hidden by the screen.
**How it works (simple terms):** *Top:* the form's name and a **date-range filter**: four preset buttons (All time, last 7/30/90 days) and From/To boxes. Every change fetches all four sets of numbers together, so every widget always shows the same period. *Four tiles:* views, completions, abandonments, completion rate. *Funnel chart:* one bar per field, how many people reached it, labelled on the bar. *Donut:* where people gave up, with a legend that shows the counts (and the biggest 7 slices; the rest fold into "Other"). *Bar chart:* average seconds per field, each bar labelled. *Field table:* time, error, correction and abandonment rates. *Recommendations:* each with a badge showing an icon **and a word** (▲ High, ◆ Medium, ▽ Low) so colour is never the only clue, then the reason (with the real number) and the suggestion. Every chart has a "View as table" fold-out and a spoken description. Hovering a mark shows a small tooltip. **Safe states:** while loading it says so; on failure it shows an error with a "Try again" button; for a form (or period) with no sessions it shows a friendly "No responses in this period" with the filter still visible, never an empty chart, `NaN` or a crash; a panel with nothing to show (no abandonments, nothing to fix) says so in words. **A race condition handled:** if you click "Last 7 days" and then quickly "Last 30 days", a slow answer for the first must not overwrite the second; each request has a "cancelled" flag, and a test proves it. **Speed for respondents:** the chart library is big (about 118 KB compressed), so the dashboard is loaded only when an admin opens it ("lazy loading"); the respondent form page stays about 110 KB.
**Rendering check (look at it):** I rendered the three charts with the real demo numbers to pictures, in light and dark mode, and looked at them. This found two real problems that tests could not: the funnel drew its last stage as a pointed triangle (which looks like "drops to zero"), now a rectangle; and the bar chart's axis labels were pale because the axis colour was also applied to the text, now set separately. After the fixes both modes look right.
**Files:** `client/src/components/Dashboard/*` (as listed) · `client/src/api/analytics.js` · `client/src/App.jsx` (lazy route) · `client/src/tests/dashboard.test.jsx` (14 tests) and `dashboardData.test.js` (10 tests).
**Try it:** `cd server && npm run seed -- --reset`, run both servers, log in as `demo@example.com` / `demo-password-123`, click Dashboard on "Demo: Job Application". Try the date buttons and the "View as table" fold-outs.
**If asked in a viva:** Why do the date filter and all widgets share one fetch? → So no two widgets can ever show different periods. How do you avoid showing old data after a quick filter change? → Each load has a cancel flag; only the latest one may update the screen. Why is the dashboard loaded separately? → Respondents should not download a chart library they never use (NFR-1.1).

### [Sprint 7 · Step 7.3] Tests, speed and a fix to the analytics engine — 2026-11-16
**Built:** 24 new client tests (dashboard screen and helpers) plus 3 engine tests; client total 86, server 158.
**What the tests check:** exact numbers appear in the tiles and the field table; every chart has a table alternative with the same numbers; priorities appear as words, High first; choosing a preset refetches all four endpoints with the same range; custom From/To; From after To shows a message and fetches nothing; the stale-answer race; loading, error + retry, "not found" (someone else's form), empty form, panels with nothing to show; no `NaN`/`undefined`/`Infinity` anywhere; the responsive CSS classes. I broke the race protection on purpose and the right test failed.
**NFR-1.2 on the dashboard (5,000 demo sessions):** the page's four requests run at the same moment. First attempt: about 1.7-3.4 s, because the recommendations request re-did the funnel's and field table's heavy work. Fix in the engine: identical requests that arrive *while one is already running* now share that one query (nothing is stored afterwards, so a later request always sees fresh data; a test proves both). Result: typically **about 0.6 s** for all four (0.58-0.76 s in most runs; one run in four spiked to about 1.8 s because this laptop was busy, load average 4). That is far inside 5 s. Chart drawing for 6 fields is instant.
**Not done by machine:** I could not open a real browser here, so these remain for you: check the page at a narrow window (the layout switches to one column), hover a chart, and use "View as table" with the keyboard. The responsive rules are tested only as CSS classes.
**Files:** `server/modules/analyticsEngine.js` - shares identical in-flight queries · `server/tests/analyticsEngine.test.js`.
**If asked in a viva:** Why is a shared in-flight query not a cache? → It exists only while the query is running; once finished it is thrown away.

### [Sprint 7 · Summary] Dashboard UI — 2026-11-16
Built and run: summary tiles, funnel, donut, time bar chart, field table, recommendations, date filter, lazy loading, empty/loading/error states. Tests: client 86, server 158, all passing. Colour sets were validated before use. Nothing from Sprint 8 was built. Requirement notes: FR-6.1 and FR-6.2 are built; the numbers match the API exactly because the screen only displays them (tests check the displayed values). Known limitations for the final report: the dashboard's recommendations request writes to the database on every view (D-12), and chart accessibility was checked with automated tests and a table alternative, not with a screen reader.


### [Sprint 8 · Step 8.1] Keeping events for a set time (`purgeOldEvents.js`) — 2026-11-16
**Built:** `npm run purge` deletes interaction events older than `EVENT_RETENTION_DAYS` (default 180); `npm run purge -- --dry-run` only counts; `--days N` overrides for one run.
**Why this, why now:** FR-4.2 says events must be kept for a configurable period (the evaluation period). Decision D-6: the period is a setting in `.env`, not a screen in the app, so no new database column was needed.
**How it works (simple terms):** Think of clearing old CCTV tapes after a set number of days. The script works out a cut-off date (today minus N days) and deletes events *before* it, a few thousand at a time so the database is never locked for long. A "dry run" lists what *would* go without deleting anything. It only touches `events`: sessions, submissions and answers stay, so totals like views and completions remain correct; only the fine-grained timings expire. It refuses nonsense like `--days 0`. Run it from a daily scheduled job if you want it automatic.
**Files:** `server/scripts/purgeOldEvents.js` · `server/tests/purge.test.js` (10 tests: dry run deletes nothing, exact cut-off, batches, bad input) · README.
**Try it:** `cd server && npm run purge -- --dry-run`.
**If asked in a viva:** Why not put the retention period in the database? → The SRS says "configurable by the admin" but the schema is fixed at 8 tables; an environment setting is the simplest configurable option and the admin (the person running the server) can change it without code. A UI setting would need a schema change (listed as a possible future step).

### [Sprint 8 · Step 8.2] Safer start-up (`config/checkEnv.js`) — 2026-11-16
**Built:** The server now refuses to start if a required setting is missing, still the placeholder from `.env.example`, or if `JWT_SECRET` is under 32 characters; it also stops announcing "Express" in response headers.
**Why this, why now:** A missing secret would otherwise show up as a confusing error at the first login, and a copied placeholder secret would make every login ticket forgeable (NFR-3.1, NFR-3.3).
**How it works (simple terms):** Before opening the door, the server checks its keys: "is the secret there, is it real, is it long enough?" If not, it prints exactly what to fix and exits.
**Files:** `server/config/checkEnv.js` · `server/server.js` · `server/app.js` (`x-powered-by` off) · tests in `security.test.js`.
**If asked in a viva:** Why fail at start-up instead of at first use? → Failing early with a clear message is cheaper and safer than running half-configured.

### [Sprint 8 · Step 8.3] Security review, written as tests (`security.test.js`) — 2026-11-16
**Built:** 16 tests that check the SPEC §6 table line by line, plus a scan of the source code.
**What they prove:** (1) **Every protected endpoint** (11 of them) answers 401 with no token, a garbage token, an expired token, a token signed with the wrong secret, and a forged `alg: none` token. (2) **Every `:formId` endpoint** answers 404 to another admin, and the owner's form is unchanged afterwards. (3) The public endpoints (health, public form, sessions, events, submit, upload) are *not* blocked by the login check. (4) CORS allows only `CLIENT_ORIGIN`, never `*`; bad JSON gives a short 400 with no stack trace or file path; no endpoint returns a password hash. (5) **All SQL is parameterised:** a scan of every route, middleware, module and script file fails if a SQL string contains `${...}` other than the two fixed fragments the analytics engine builds itself, or is built by joining strings. (6) `.env` and uploads are not tracked by git, and no tracked file contains the real database password, JWT secret or salt. (7) The server refuses weak settings.
**Tested the tests:** I broke the code on purpose: putting `${email}` into a query, and joining strings into a query. The first mutation was caught. The second was **not** caught at first, because my pattern did not allow an escaped quote; I fixed the pattern and re-ran the mutation until it failed as it should. Lesson: a security test that can be fooled is worse than none.
**Dependency check:** `npm audit` reports 0 vulnerabilities in both packages.
**Honest limits (see Known limitations):** no login rate-limiting, and anyone with a valid published form can upload files (each capped at the field's size, at most 25 MB).
**Files:** `server/tests/security.test.js`.
**If asked in a viva:** How do you know there is no SQL injection? → Every query uses `?` placeholders, and a test fails if any query text contains request data. How do you know a route is protected? → A table of every endpoint is tested with five kinds of bad ticket.

### [Sprint 8 · Step 8.4] 50 respondents at once (`loadTest.js`, `concurrency.test.js`) — 2026-11-16
**Built:** A script (and an automated test) that simulates many respondents at the same moment: each opens the public form, starts a session, sends batches of events shaped exactly like the tracker's, then submits or leaves. It counts every event the server **acknowledged** (HTTP 202) and checks that every one is really in the database, exactly once.
**Why this, why now:** NFR-2.1 and SRS 2.4 ask for no loss of acknowledged events and a demo of 50 concurrent respondents. This is the proof.
**Result (live server):** 50 respondents: 35 submitted, 15 abandoned, 0 HTTP problems, **1,288 of 1,288 events stored, all with distinct ids**. 200 respondents (four times the requirement): 5,274 of 5,274 stored, 0 problems, in 0.7 seconds. The test also checks that each session's final status is right and that exactly one `form_submitted` exists per submission. **Tested the test:** I made the server acknowledge events without saving them; the test failed ("expected 35 to be 1324"), then passed again after restoring the code.
**Files:** `server/scripts/loadTest.js` · `server/tests/concurrency.test.js` · `server/tests/helpers/loadCleanup.js` · `npm run loadtest`.
**If asked in a viva:** What does "no data loss" mean here? → Every event the server said 202 to is in the table. The remaining risk (listed below) is a crash in the instant between the 202 and the save.

### [Sprint 8 · Step 8.5] Accessibility numbers, demo kit and traceability — 2026-11-16
**Built:** `docs/TRACEABILITY.md` (every one of the 22 functional and 14 non-functional requirements with where it is built, the test or measurement that proves it, and a status), `docs/USABILITY.md` (the stopwatch protocol for NFR-4.1 and a hands-on accessibility checklist for NFR-4.2), `docs/DEMO.md` (a 5-minute script that follows the SRS use case, with expected screens and a backup plan).
**What I measured for NFR-4.2:** the contrast of every colour on the respondent page, computed from the real compiled CSS: body text 21:1, labels 10.3:1, error text 6.4:1, Submit button 6.8:1, links 8.8:1, input borders 4.8:1, all above the WCAG AA minimums (4.5:1 for text, 3:1 for borders).
**What a machine cannot prove (stated plainly, not hidden):** NFR-4.1 needs a real non-coder with a stopwatch (the protocol is written); NFR-1.1 needs a stopwatch in a real browser; NFR-4.2 still wants one keyboard-only and screen-reader pass by a person. These are marked **Pending** in the traceability table.
**If asked in a viva:** How do you show every requirement is met? → The traceability table: one row per requirement with a test name or a measurement; the three that need a person are marked and have a written procedure.

### [Sprint 8 · Step 8.6] Fresh-clone test and the demo, twice — 2026-11-16
**What I did:** cloned the committed branch into a new folder (no `.env`, no private rules file, no `node_modules`), created a **brand-new empty database**, and followed the README step by step: created `.env` from the template; started the server with the unfilled template (it refused with a clear message, as designed); installed both packages; `npm run db:init` made the tables; **185 server tests and 86 client tests passed** on the clean database. Then I ran the demo twice in a row on that database (`seed --reset`, start the server, read the dashboard numbers): both runs gave **byte-for-byte identical** output (5,000 views, 58.5% completion, HIGH Resume Upload 35% and Cover Letter 45.0 s). The load test and the purge dry-run also worked from the clone. Finally I deleted the temporary database and its permissions.
**If asked in a viva:** Why a fresh clone? → "It works on my machine" proves little; a new folder and an empty database prove the README is complete.

### [Sprint 8 · Summary] Hardening, QA, demo — 2026-11-16
All eight sprints are built. Final state: 8 tables, 19 endpoints (16 from the SPEC + 3 small additions), 185 server tests and 86 client tests passing, `npm audit` clean, security tests, 50-respondent (and 200-respondent) concurrency proof, fresh-clone proof, demo repeatable. Three requirements are not machine-provable and are clearly marked Pending with written procedures: NFR-1.1 (browser stopwatch), NFR-4.1 (non-coder timed walkthrough), NFR-4.2 (hands-on keyboard and screen-reader pass). Decision D-6 confirmed (retention is an `.env` setting).

---

## Known limitations (be upfront about these in the viva)
1. **Acknowledge-then-save (NFR-2.1):** the Event API replies 202 *before* saving (the SRS asks for an immediate reply, so typing never waits). It retries a failed save once. If the server crashes in the instant between the reply and the save, that batch is lost. A real queue (Redis or similar) would close this gap; the code is arranged so only one function (`enqueue`) would change (NFR-6.1).
2. **Refreshing the admin page logs you out:** the login ticket is kept only in memory (safer against script injection). An expired ticket is noticed on the next request, which gets a 401.
3. **Events sharing the same millisecond have no natural order.** The analytics engine fixes a stable order (focus before blur), which is right in practice; real people are slower than a millisecond.
4. **localStorage limits:** the offline queue keeps at most 1,000 events; two tabs share one queue (duplicates are removed by event id).
5. **Public uploads:** anyone who can open a published form can upload a file to a file field. Each file is capped at the field's limit (at most 25 MB) and named randomly, but there is no per-visitor quota. A production version should require a live session and add rate limiting.
6. **No login rate-limiting or lockout.** A password-guessing attack is only slowed by bcrypt's cost, not blocked.
7. **HTTPS is a deployment matter.** Local development uses HTTP; production must terminate TLS (the README says so). Behind a reverse proxy, set Express's `trust proxy` so the hashed visitor address is meaningful.
8. **The dashboard's recommendations request writes to the database every time** it is viewed (decision D-12: the stored list is always the latest run).
9. **Chart accessibility** was checked with automated tests, contrast measurements and a table alternative for every chart, not with a screen reader. Real-browser checks are listed in `docs/USABILITY.md`.
10. **Retention is a setting in `.env`**, not a screen in the app (D-6). Changing it needs access to the server.
11. **Synthetic data only:** the demo uses made-up visits (as the SRS requires). Thresholds were set from the SPEC and one demo-data parameter was tuned to show the High tier (disclosed in Sprint 6).

## Viva cheat sheet: short answers
| Question | Short answer |
|---|---|
| What does DFUA do? | Admin builds and publishes a form; a script in the respondent's browser records *which field, how long, errors, where they quit* (never what they type); the server turns that into metrics, charts and rule-based advice. |
| Why three modules (tracker, analytics, recommendations)? | NFR-5.1: each can change without touching the others; the two engines are pure (database in, plain objects out) so they test without a web server. |
| How do you stop one admin seeing another's forms? | An ownership check on the server looks the form up by its id **and** the logged-in admin's id; no match gives 404. The UI is not trusted. |
| How are passwords stored? | Only as bcrypt hashes (cost 12); a test checks the stored value is a 60-character `$2b$12$` hash and never appears in a response. |
| How do you avoid recording what people type? | The tracker only reads *how long* a value is; the server then keeps only an allowlist of metadata (`chars`, short codes) and throws everything else away. |
| What if the network drops? | Events stay in memory and localStorage, are retried, and carry unique ids so the server ignores repeats. |
| How do you know nothing is lost under load? | Script with 50 (and 200) simultaneous respondents: every event the server acknowledged is counted in the database, exactly once. |
| Why reply 202 before saving? | So the browser never waits for the database. The trade-off (a crash in that instant) is documented. |
| How are abandonment and the funnel defined? | Abandoned = a visit that ended without submitting (or still open after 30 minutes). Where they left = the last field they focused. Funnel = how many sessions reached each field. |
| How is a metric tested? | Eight tiny made-up sessions whose numbers were worked out by hand first; the engine must match exactly; then I broke the engine on purpose to confirm the tests fail. |
| What are the recommendation rules? | Five fixed rules (abandon at / before a field, errors, corrections, slow) compared with Low/Medium/High thresholds from a config file; each recommendation quotes the real number. No machine learning. |
| Why is the dashboard fast? | One query per kind of data, then counting in JavaScript; identical simultaneous requests share one query. 5,000 sessions take about 0.6 s (limit 5 s). |
| What is not proven by machines? | NFR-1.1 (browser stopwatch), NFR-4.1 (non-coder timing), NFR-4.2 (hands-on keyboard/screen-reader); procedures are in `docs/USABILITY.md`. |
| How do I run it from scratch? | README: create database and user, copy `.env.example` to `.env`, `npm install` in both folders, `npm run db:init`, then `npm run dev` in both. |
