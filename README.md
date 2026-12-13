# Job Hunt Pipeline

A personal job-search tracker that runs as a Claude artifact: a single-page app with a live database, Gmail and Google Calendar import, and LLM-powered features. I built it for my own search for a senior backend role, and it holds the applications, interviews and companies I track.

> This repository is the source. The app runs only inside Claude (claude.ai), because its database, sign-in, connectors (Gmail, Google Calendar) and model calls come from the Claude artifact runtime. Opened as a plain web page, it shows the sign-in notice. My own data lives in the artifact's database and is not in this repository.

## What it does

- **Pipeline:**
  - a board of applications by stage (Wishlist → Applied → Screening → Interviewing → Offer → Closed), sortable by date, company or interest;
  - an agenda and a calendar view;
  - "why it closed" notes on every rejection.
- **Gmail and Calendar import:**
  - finds recruiter emails and interview invites and suggests new or updated applications;
  - merges duplicate applications and duplicate interview events;
  - detects rejections;
  - turns emails into to-dos and drafts replies with free time slots from the calendar.
- **Companies:** 190+ open backend roles in Tel Aviv and remote, gathered from LinkedIn, Glassdoor, investor job boards and funding news. They can be filtered by industry, size, stage and Python signal, and matched against a LinkedIn connections export to find warm contacts.
- **Company research:** a brief built from the company's site, the job posting and Glassdoor (through a paid API with a monthly call cap, and a confirmation before every call).
- **Interview tools:**
  - post-interview debriefs and thank-you reminders;
  - mock interviews based on the actual posting;
  - CV versions with a CV-to-posting match score;
  - cover letters and offer comparison.
- **Learning:** a skills-gap analysis across all saved postings, and a learning hub with lessons and quizzes.

## How it works

- **One HTML file** with vanilla JavaScript and no framework or build step. A shared helper object (`window.JH`) keeps the tabs consistent.
- **Data:** a document database provided by the artifact runtime, with live snapshots per collection under `data/users/{uid}/tracker/…`, autosave and optimistic UI.
- **Gmail search:** one broad query matched about 8,300 emails and buried real recruiter replies past the result limit. It was replaced by several narrow, parallel queries: recruiting-system senders (Comeet, Greenhouse, Lever, Ashby, Workday…), job words in subjects including Hebrew, tracked companies in small batches, and the Promotions and Social tabs. Results are sorted newest first.
- **LLM calls:** the artifact runtime's model API, used for email classification, extraction of next steps, research briefs, match scoring and mock interviews.

## How it was built

I built this with Claude Code as an agentic coding workflow. I wrote the requirements and named concrete failing examples for each bug. I reviewed the changes and verified fixes against the live data and in the browser. Most of the code was written by the AI. What I'd point to is the product and debugging work: finding root causes such as the Gmail query that hid recruiter replies, or debrief text lost after a stalled save.
