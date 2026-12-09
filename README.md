# AI Secretary: Automated Job-Intake Pipeline

A personal workflow automation that turns hundreds of job-alert emails into a scored, de-duplicated, trackable pipeline.

> **Scope:** Built and running for personal use. Rule-based scoring; no paid AI model calls.

## The business problem

Job-alert emails pile up faster than anyone can read them. Reviewing them by hand is slow and inconsistent: duplicates slip through, good matches get buried, and there's no record of what was reviewed, applied to or expired. It's the same intake-triage problem many small teams face with leads, tickets or orders.

## What I built

| Area | What I did |
|---|---|
| Intake | Pulls job-alert emails over IMAP and parses each posting into structured records |
| Data store | SQLite database with lifecycle states: backlog, pipeline (applied), archive, expired, deleted |
| De-duplication | Collapses the same posting across emails and runs |
| Scoring | Rule-based fit scoring against defined criteria and resume profiles, with signals for remote work, salary and freshness |
| Dashboard | Web dashboard with Daily Digest, Backlog, Pipeline, Archive, Expired and System Status views |
| Operations | 7-stage intake pipeline with per-stage counts, run log, source health and a database sweep |

## Pipeline

```
Email alerts ─IMAP─> Detect ─> Identify jobs ─> Fetch ─> Parse ─> Score ─> De-duplicate ─> Dashboard refresh
                                                                              │
                                                                         SQLite store
```

## Results (from the System Status view)

| Measure | Value |
|---|---|
| Logged pipeline runs | 66 |
| Largest single run | 912 emails scanned, 2,166 jobs processed in about 20 minutes |
| Jobs tracked in the database | 4,340 |

![System Status](docs/system-status.png)


## Design decisions

- **Rules before AI:** deterministic scoring is explainable, free to run and easy to tune. AI enrichment can be added where rules fall short.
- **Visibility at every stage:** each run records counts per stage, so a stall or drop-off shows up immediately.
- **Lifecycle, not just a list:** postings move through clear states, so expired and stale items leave the working view.

## What I'd improve next

- Fetch full job descriptions to sharpen scoring beyond titles and metadata
- Add a staleness alert when no successful run has occurred in 48 hours

## Stack

Python · IMAP · SQLite · React dashboard
