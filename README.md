# StudySprint – Smart Study Planner (IAIB 2026)

A browser-based study tracker. Students log study sessions, set a weekly hours goal, and get a dashboard and alerts showing neglected or weak subjects.

**Live app:**  https://shoryaprakash7-maker.github.io/Study-Sprint/
**Demo video:** _add your unlisted YouTube / Drive link here_

## Features
- **F1 Add entry:** date, subject, minutes, confidence (1–5). Rejects blank fields, zero/negative/decimal minutes, minutes above 1440, invalid or future dates.
- **F2 Saved history:** newest first, stored in the browser (localStorage), so it survives refresh.
- **F3 Edit and delete:** dashboard, chart, progress and alerts update immediately.
- **F4 Filter and search:** subject search, subject filter, and date range.
- **F5 Goal and dashboard:** weekly hours goal, hours in the last 7 days, per-subject bar chart, weakest subject (lowest recorded confidence, latest session wins ties), progress bar.
- **F6 Smart alerts:** "You haven't studied X for N days. Time to revise it!" for any subject with no session in 3+ days, and "You're N hours short of this week's target." (or a target-reached message).

## Bonus features
- **Exam countdown:** save an exam name and date; shows days left and a dated alert.
- **Study streak:** consecutive days with at least one session.
- **Focus timer:** countdown timer; "Log this session" pre-fills the entry form with the minutes studied.
- **Revision reminders:** alert when your latest confidence in a subject is 1 or 2.

"This week" means the last 7 days, including today and the 6 days before it.

## Run it
Open `index.html` in a browser. No build step, no server, no login.

To publish: push this folder to GitHub, then Settings → Pages → deploy from the `main` branch root.

## Screenshots
_Add desktop and phone screenshots here._

## Tools used
- Claude (Anthropic AI assistant) to generate the code
- Google Fonts: Bricolage Grotesque
- No other libraries; plain HTML, CSS and JavaScript

All data is fictional sample data. No secrets or API keys are in this repository.
