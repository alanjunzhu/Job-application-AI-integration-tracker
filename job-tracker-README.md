# Job Application Tracker

A single HTML file that turns a job posting into a Claude prompt, then tracks what happens next.

## Getting started

1. **Double-click `job-tracker-blank.html`** — it opens in your browser. No install, no account, no server.
2. Go to the **Profile** tab and paste your résumé. This gets folded into every prompt, so the fit assessments compare against you rather than guessing.
3. Paste a job posting into **Capture** and press **Autofill**.

Use Chrome, Edge, Firefox or Safari — all work.

## How it works

**Capture** — paste an entire job page, junk and all. Autofill pulls out the company, role, location, salary, deadline, req ID and posting date, and strips the nav and cookie banners. Anything it can't find, you type in.

**Generate the prompt** — builds a prompt asking Claude to assess your fit first, then write the cover letter. Paste it into a fresh Claude conversation.

**Decide** — read Claude's assessment, then choose whether it goes in the tracker. Nothing is saved until you decide, so you can evaluate a posting without cluttering anything.

**Track** — statuses run Interested → Applied → Scheduled → Phone Screen → Interview → Final Round → Offer. Log an upcoming call and it counts down on the front page, then advances itself once the time passes.

**Needs attention** — deadlines, quiet applications, interviews to prep for, and applications old enough to presume rejected (60 days silent after applying, 30 days after they'd engaged). Presumed rejections are flagged, never applied automatically.

**Analytics** — funnel, fit score vs. outcome, response rate by source, response time, cycle time per stage, and response rate by how old the posting was. All live as you edit.

## Your data

Everything is stored **in your browser only**. Nothing is uploaded anywhere. That has one consequence worth understanding: clearing your browsing data deletes your tracker.

So: **Data / Tableau → Backup everything (.json)** now and then. The app reminds you if it's been two weeks.

Also available there: CSV export (one row per application), a status-events CSV for cycle-time analysis, and an Excel workbook with both sheets. Point Tableau or Excel at those.

If you break something, **Restore a snapshot** rolls back — the app keeps the last 20 automatically.

### Opening it two different ways will split your data

Browsers store data per-origin. If you open the file directly *and* also serve it from a local server, those are two separate stores with two separate trackers that can't see each other. Pick one way and stick to it.

If it happens anyway, **Data / Tableau → Compare with a backup** shows exactly what each side has, and **Merge a backup in** combines them without deleting anything.

## Notes

- The company-name detector knows ~100 employers by name and infers the rest from the URL or the posting text. Correct it once and it remembers that employer.
- Posting dates from LinkedIn and Indeed are marked as refresh dates, because those platforms reset the counter on repost. "30+ days ago" is recorded as a floor, not an exact date.
- **Connect folder** (Auto-backup) only works when the page is served over `http://localhost` in Chrome or Edge. Most people should ignore it and use the Export buttons.
