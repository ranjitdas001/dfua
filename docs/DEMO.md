# Demo script (5 minutes) - "Respondent fills and abandons a form"

Follows the SRS sample use case (section 4.1): a respondent reaches **Resume Upload**, hesitates and
closes the tab; the admin then sees it on the dashboard.

## Before you start (once, 2 minutes)
```bash
cd server && npm run seed -- --reset          # 5,000 synthetic visits on "Demo: Job Application"
cd server && npm run dev                      # terminal 1
cd client && npm run dev                      # terminal 2
```
The seed also adds four smaller demo forms, each with a different story (handy for questions):
**Event Registration** (people mistype the email), **Customer Feedback** (a healthy form, almost no
advice), **Scholarship Application** (many problems at once), **Newsletter Signup** (a draft, no data yet).

Open http://localhost:5173/login. Admin account: `demo@example.com` / `demo-password-123`.
Have a second, private browser window ready for the respondent.

## The script

### Step 1 (0:00)
- **Do:** Log in as the demo admin.
- **Say:** "Admins must log in; everything below is protected."
- **Expect:** "Your forms" list with *Demo: Job Application* (Published).

### Step 2 (0:30)
- **Do:** Click **Edit** on it.
- **Say:** "The admin builds forms with five field types and sets rules, no code."
- **Expect:** Builder: 6 fields (Full Name, Email, Phone, Resume Upload, Cover Letter, City), required ticks, reorder arrows. Go back.

### Step 3 (1:00)
- **Do:** On the list, click **Copy link**. Paste it into the private window.
- **Say:** "Respondents need no login. A form that is unpublished shows 'not available'."
- **Expect:** The public form with the **privacy notice** at the top.

### Step 4 (1:30)
- **Do:** Type a bad email, tab away. Fix it. Fill the next fields. Click into **Resume Upload** and **close the tab**.
- **Say:** "Behind the scenes a tiny tracker records which field, for how long, errors, corrections, never what I typed."
- **Expect:** Error text appears and clears; no visible tracking.

### Step 5 (2:15)
- **Do:** Back in the admin window, open the form's **Dashboard**.
- **Say:** "Now the same data as metrics."
- **Expect:** Four tiles (views, completions, abandonments, completion rate), funnel, donut, time chart, field table, recommendations.

### Step 6 (2:45)
- **Do:** Point at the funnel and donut.
- **Say:** "About a third of people who reach **Resume Upload** give up there. That is where I just left."
- **Expect:** Funnel narrows sharply at Resume Upload; the donut's big slice is Resume Upload.

### Step 7 (3:30)
- **Do:** Point at the bar chart and field table.
- **Say:** "Cover Letter is the slow field, about 45 seconds. Resume has the most errors."
- **Expect:** Cover Letter bar is longest; Resume Upload row shows about 39% errors.

### Step 8 (4:00)
- **Do:** Read the top recommendations.
- **Say:** "Rule-based, no machine learning: each shows the number behind it."
- **Expect:** HIGH Resume Upload (abandonment), HIGH Cover Letter (time), MEDIUM errors/corrections, a few LOW notes.

### Step 9 (4:30)
- **Do:** Click **Last 7 days**, then **All time**. Open "View as table" under the funnel.
- **Say:** "Everything filters by date, and every chart has a table for accessibility."
- **Expect:** All widgets update together.

### Step 10 (5:00)
- **Do:** Done.
- **Say:** |

Optional extra (30 seconds): stop the server, start it with `THRESHOLD_ABANDONMENT_HIGH=0.40 npm start`,
reload the dashboard: the Resume Upload abandonment drops from High to Medium ("thresholds are configurable").

## If something goes wrong (backup plan)
| Problem                                   | Fix                                                                                                                                                       |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Dashboard is empty                        | `cd server && npm run seed -- --reset` then reload.                                                                                                       |
| Database not running (Mac, Homebrew)      | `brew services start mysql@8.4`, wait 10 seconds.                                                                                                         |
| "Cannot start" error from the server      | Read the message: a secret is missing in `.env` (copy `.env.example`).                                                                                    |
| Login fails                               | The demo admin is created by the seed command; run it again.                                                                                              |
| Network/browser problem at the venue      | Everything runs on `localhost`; no internet is needed. If the browser misbehaves use another browser.                                                     |
| The live respondent step does not show up | Run `cd server && npm run loadtest` (50 simulated respondents, same events as a browser) and say so; then refresh the dashboard.                          |
| Total failure                             | Show the screenshots/recording taken beforehand (take them after the first successful run), plus `docs/TRACEABILITY.md` and the test output (`npm test`). |

## Run it twice
The seed command resets the demo form, so the script can be repeated on a clean slate any number of times.
