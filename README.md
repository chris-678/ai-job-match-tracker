# AI Job Match Tracker

A free job matching and application tracking tool by [Skillzversity](https://skillzversity.com), including the AI Career Agent that watches public job boards for roles matching your resume.

Live tools: https://skillzversity.com/tools/job-tracker/ and https://skillzversity.com/tools/career-agent/

## What it does

- Add a job by paste or link and see an honest, explainable match score against your resume
- Tailoring checklist and a cover letter draft written from your real history
- Application pipeline from Saved to Offer, with opt-in deadline reminders
- AI Career Agent scans public job boards (Himalayas, MyJobMag, Arbeitnow, RemoteOK), labels eligibility honestly and queues matches for your approval
- Opt-in email digest of new matches
- Free and unlimited for Skillzversity students

The user reviews and submits every application themselves. There is no auto-apply, by design.

## How it is built

- WordPress plugin (PHP 8, strict types) with a vanilla JavaScript front end
- Match scoring, AI tailoring, mail and partner modules under `includes/`
- Career Agent layer (`class-svca-agent.php`) with approval queue and pause controls
- Agent-ready data model: profiles and job records carry source, match data and full status history

## Repository layout

- `sv-job-tracker.php` — plugin bootstrap, routes and page rendering
- `includes/` — AI matching, Career Agent, mail and partner modules
- `assets/` — front-end CSS and JavaScript for the tracker and agent

Part of the Skillzversity Career Tools suite, alongside the AI Resume Builder and the AI Interview Practice Studio.
