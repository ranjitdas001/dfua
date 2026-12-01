# Requirements traceability matrix

Every requirement of the SRS, where it is built, and the evidence. "Test" names are files
under `server/tests/` or `client/src/tests/`; run them with `npm test` in each folder.

Status key: **Verified** = automated tests (and, where noted, a live run) pass.
**Verified + manual** = automated evidence is complete, one human check is still open (listed in the last column).
**Pending** = cannot be proved by a machine; the exact check is written down.

## Functional requirements

| ID | Where it lives | Evidence | Status |
|---|---|---|---|
| FR-1.1 | `server/routes/forms.js`, `client/.../FormBuilder/*` | `forms.test.js` "creates a form with all five field types..."; `formBuilder.test.jsx` "adds fields of each type..." | Verified |
| FR-1.2 | `forms.js` (rules), `middleware/upload.js`, `FormFill/validate.js` | `forms.test.js` (9 bad-input cases); `fill.test.js` (required/email/number/option/file rejected on the server); `upload.test.js` (oversize -> 400) | Verified |
| FR-1.3 | `forms.js` (publish), `FormEditor.jsx` | `forms.test.js` "publishes with a long URL-safe link..."; `formBuilder.test.jsx` "publishes in ONE click..." | Verified |
| FR-1.4 | `forms.js` (GET/PUT/unpublish), `FormList.jsx` | `forms.test.js` edit and unpublish cases; `fill.test.js` "refuses a submit once the form is unpublished" | Verified |
| FR-2.1 | `forms.js` (public), `FormFill.jsx` | `fill.test.js` "shows a published form to anyone..."; `formFill.test.jsx` "opening the form"; `security.test.js` public endpoints reachable | Verified |
| FR-2.2 | `FormFill.jsx`, `validate.js` | `validate.test.js`; `formFill.test.jsx` "inline validation" (message appears on blur, clears when fixed) | Verified |
| FR-2.3 | `forms.js` (submit) | `fill.test.js` "saves the submission, the answers, closes the session..."; double-submit and simultaneous-submit tests | Verified |
| FR-3.1 | `client/src/tracker/eventTracker.js` | `eventTracker.test.js` (focus, input, blur, error, correction, field_completed); live run with the real tracker (events in `events` table) | Verified |
| FR-3.2 | `eventTracker.js` (opened, abandoned), `forms.js` (form_submitted, D-4) | `eventTracker.test.js` "abandonment"; `fill.test.js` (one form_submitted); `events.test.js` "abandonment" | Verified |
| FR-3.3 | `eventTracker.js`, `routes/events.js` | `eventTracker.test.js` (every event has session, form, field ids); `events.test.js` (unknown session/field rejected) | Verified |
| FR-3.4 | `eventTracker.js` (500 ms batches, max 100), `routes/events.js` (202) | `eventTracker.test.js` "batching"; `trackerLatency.test.js`; `concurrency.test.js` | Verified |
| FR-4.1 | `server/db/schema.sql`, routes | `npm run db:init` (8 tables, 5 indexes); `fill.test.js`, `events.test.js`, `concurrency.test.js` store and read back every entity | Verified |
| FR-4.2 | `server/scripts/purgeOldEvents.js`, `.env` `EVENT_RETENTION_DAYS` | `purge.test.js` (dry run, exact cut-off, batches, bad input); README | Verified |
| FR-5.1 | `modules/analyticsEngine.js` `getSummary` | `analyticsEngine.test.js` (hand-calculated); `analytics.test.js` | Verified |
| FR-5.2 | `analyticsEngine.js` `getFieldMetrics` | `analyticsEngine.test.js` (time, error, correction; hand-calculated) | Verified |
| FR-5.3 | `analyticsEngine.js` `getFunnel` + abandonment | `analyticsEngine.test.js` (reached, dropped, drop_rate; out-of-order and skipped fields) | Verified |
| FR-6.1 | `client/.../Dashboard/*` | `dashboard.test.jsx` (tiles, funnel, donut, bar, field table, recommendations, table alternatives); charts rendered to images and inspected in light and dark mode | Verified + manual (open it in a real browser) |
| FR-6.2 | `DateRangeFilter.jsx`, `Dashboard.jsx`, `routes/analytics.js` | `dashboard.test.jsx` "date range filter" (all widgets refetch, stale answers ignored); `analytics.test.js` "date range" | Verified |
| FR-7.1 | `config/thresholds.js`, `modules/recommendEngine.js` | `recommendEngine.test.js` (every rule at its exact boundary); `thresholds.test.js`; live: changing `THRESHOLD_ABANDONMENT_HIGH` changes the priority | Verified |
| FR-7.2 | `recommendEngine.js`, `GET /analytics/:id/recommendations`, `Recommendations.jsx` | `recommendEngine.test.js` (SRS example rule, ordering); `recommend.test.js` (hand-calculated list, saved rows) | Verified |
| FR-8.1 | `routes/auth.js`, `middleware/auth.js`, `Auth/*` | `auth.test.js`; `security.test.js` (every protected endpoint -> 401 with no/garbage/expired/forged/"none" token); `auth.test.jsx` | Verified |
| FR-8.2 | `middleware/ownership.js` | `forms.test.js` and `analytics.test.js` (admin B gets 404); `security.test.js` (all :formId endpoints) | Verified |

## Non-functional requirements

| ID | Where it lives | Evidence | Status |
|---|---|---|---|
| NFR-1.1 | lazy-loaded dashboard; small respondent bundle | Server answers the form page in about 3 ms and the public form data in about 3 ms (Sprint 3 measurements); respondent bundle about 110 KB gzipped, chart library not included | Pending: stopwatch in a real browser on broadband (target 2 s) |
| NFR-1.2 | `analyticsEngine.js` | 5,000 sessions / 211,805 events: the dashboard's four requests together take about 0.6 s (0.58-0.76 s typical, one spike to 1.8 s on a busy laptop); target 5 s | Verified |
| NFR-1.3 | `eventTracker.js` | `trackerLatency.test.js`: about 16 microseconds added per keystroke (limit 50,000) | Verified |
| NFR-2.1 | `routes/events.js` (idempotent save, retry once) | `events.test.js` (retry, failure handling); `concurrency.test.js` and live `npm run loadtest`: 50 respondents = 1,288/1,288 events stored, 200 respondents = 5,274/5,274, none lost, none duplicated | Verified (known trade-off: 202 is sent before the save, see explanation.md) |
| NFR-2.2 | `eventTracker.js` (localStorage queue, retry) | `eventTracker.test.js` "losing and regaining the network"; live run with a real 2-second outage: 9/9 events delivered after reconnect | Verified |
| NFR-3.1 | `middleware/auth.js` on every admin route | `security.test.js` endpoint matrix | Verified |
| NFR-3.2 | tracker sends lengths only; allowlist in `routes/events.js` | `eventTracker.test.js` "never puts typed text in any request"; `events.test.js` "keeps only the allowlisted metadata"; live scan of `events` found no typed text | Verified |
| NFR-3.3 | `routes/auth.js` (bcrypt cost 12) | `auth.test.js` (60-char `$2b$12$` hash, never in responses) | Verified |
| NFR-4.1 | `FormEditor.jsx` (defaults, one-click publish) | `formBuilder.test.jsx` (ready-to-use labels, publish in one click, link shown) | Pending: timed walkthrough with a non-coder (protocol: `docs/USABILITY.md`) |
| NFR-4.2 | `FormFill.jsx` | `formFill.test.jsx` (labels, text errors linked by aria, focus moves to first error, native controls); contrast of all respondent-page colours 4.84:1 or better (AA needs 4.5:1 for text, 3:1 for borders); `docs/USABILITY.md` | Verified + manual (keyboard-only and screen-reader pass) |
| NFR-5.1 | `eventTracker.js`, `analyticsEngine.js`, `recommendEngine.js` | each has a test that it imports no framework (`eventTracker.test.js`, `analyticsEngine.test.js`, `recommendEngine.test.js`) | Verified |
| NFR-5.2 | plain Node + Express + MySQL, README | fresh-clone check from the README steps (see the Sprint 8 entry in `explanation.md`) | Verified |
| NFR-6.1 | `enqueue()` in `routes/events.js` | `events.test.js` "failure handling"; one function is the only place that would change to add a queue | Verified |
| NFR-7.1 | privacy notice in `FormFill.jsx` | `formFill.test.jsx` "shows title, a visible label..., and the privacy notice" | Verified |

## Summary
- 22 functional requirements: 22 verified (FR-6.1 also wants one look in a real browser).
- 14 non-functional requirements: 11 verified, NFR-4.2 verified with one manual check left, and **two that need a person**: NFR-1.1 (stopwatch in a real browser) and NFR-4.1 (a non-coder builds and publishes a form in under 10 minutes).
