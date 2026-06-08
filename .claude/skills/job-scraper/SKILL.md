---
name: job-scraper
description: Search and rank job postings from Israeli and global job boards for the candidate's profile, used by /scrape.
---

# Job Scraper (Israel + global)

Backs the `/scrape` command. Orchestrates search across two tracks and hands ranked results to the candidate.

## Track A — Israeli boards

Search local boards for postings matching the candidate's target roles, skills, and locations (configured in the "Search preferences" section of `CLAUDE.md`):

- **AllJobs** (alljobs.co.il)
- **Drushim** (drushim.co.il)
- **LinkedIn Israel** (linkedin.com, filtered to Israel)
- **JobMaster** (jobmaster.co.il)
- Any others the candidate adds during `/setup --section search`

> If a board blocks automated fetches, fall back to asking the candidate to paste search-result pages or individual postings directly.

## Track B — global / remote

Search international boards (LinkedIn, Indeed, Wellfound, remote-focused boards) for roles open to Israel-based candidates — filter to remote-friendly postings or companies known to hire from Israel.

## Process

1. Build search queries from `CLAUDE.md` search preferences (roles, skills, locations).
2. Run searches across both tracks.
3. Deduplicate against `job_scraper/seen_jobs.json` (create if absent) so repeated runs don't resurface the same postings.
4. Score each result using `.claude/skills/job-application-assistant/03-job-evaluation.md`.
5. Present results sorted by fit score with title / company / location / posting language / score+rationale / URL, and offer to chain directly into `/apply <url>`.

## State

Track seen postings under `job_scraper/` (e.g. `seen_jobs.json`) so `/scrape` is idempotent across runs — gitignore actual state if it grows large or contains personal search history you don't want versioned.
