# AI Secretary: Resume-Matched Job Intelligence

**Every morning, hundreds of job alerts. AI Secretary reads them all, so I only read the ones that fit.**

![Daily Digest](docs/daily-digest.png)

> **Scope:** Built and in daily personal use. Match scoring is rule-based against defined resume profiles; no paid AI model calls.

## The problem

Serious job searching means too many postings and not enough hours. LinkedIn alerts arrive by the hundred, the same role shows up in several emails, and strong matches get buried under noise. Reading every one by hand is slow and inconsistent, and nothing tracks what was reviewed, applied to or expired.

## What it does

- **Resumes become scoring profiles.** My resumes are loaded into the database, so every posting is measured against the experience I actually have.
- **Alerts are scanned automatically.** It reads incoming LinkedIn job-alert emails, extracts each opportunity and removes duplicates.
- **Every posting gets a match score.** Each job is scored against my resume profiles, with a breakdown for role and responsibility match, domain alignment, title alignment and work preference. Postings that clear the threshold reach the **Daily Digest**, tagged Apply, Review or Skip, with the best-fit resume recommended.
- **Every opportunity is tracked from start to finish.** Backlog, Pipeline (applied), Archive and Expired views keep the working list clean.
- **System health is visible.** The System Status view shows each run's stages, counts, run log and source health.

**Daily Pull** is a manual trigger: one click pulls any new LinkedIn alert emails, then scores them and adds them to the dashboard.

## How it works

```
LinkedIn job alerts ─IMAP─> Detect ─> Identify jobs ─> Fetch ─> Parse ─> Score vs. resumes ─> De-duplicate ─> Daily Digest
                                                                                │
                                                          SQLite: jobs, resume profiles, lifecycle states
```

## Results

| Measure | Value |
|---|---|
| Largest single run | 912 emails scanned and 2,166 opportunities processed in about 20 minutes |
| Opportunities tracked | 4,340 |
| Automated runs logged | 66 |

![System Status](docs/system-status.png)

## Beyond job searching

The same engine (intake, scoring against defined criteria, a prioritized digest, lifecycle tracking) fits any team buried in incoming volume:

- Recruiters screening candidates
- Sales teams qualifying leads
- Procurement reviewing bids
- Service desks triaging requests

## Design decisions

- **Explainable scoring:** every score shows its breakdown, so a recommendation can be checked rather than trusted blindly.
- **Rules first:** deterministic scoring is predictable, free to run and easy to tune; AI enrichment can be added where rules fall short.
- **Visibility at every stage:** each run records counts per stage, so a stall or drop-off shows up immediately.

## Stack

Python · IMAP · SQLite · React dashboard
