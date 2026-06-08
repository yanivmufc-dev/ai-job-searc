---
description: Search Israeli and global job boards for postings matching the candidate's profile, ranked by fit
---

# /scrape

Search for job postings across two tracks and present them ranked by fit.

## Steps

1. **Read the profile.** Load `CLAUDE.md` and the candidate-profile skill files. If the profile is empty, tell the candidate to run `/setup` first.

2. **Search track A — Israeli boards.** Search local job boards (AllJobs, Drushim, LinkedIn Israel, JobMaster, and any others configured in the search-preferences section of `CLAUDE.md`) using the candidate's target roles, skills, and location preferences.

3. **Search track B — global/remote.** Search international boards (LinkedIn, Indeed, Wellfound, remote-specific boards) for postings open to Israel-based candidates — filter for remote roles or companies known to hire from Israel.

4. **Deduplicate** results across both tracks and previous runs (track seen postings so re-running `/scrape` doesn't repeat work).

5. **Score each posting** against the candidate's profile using the criteria in `.claude/skills/job-application-assistant/04-job-evaluation.md` (skills match, experience level, culture/location fit, career-direction alignment).

6. **Present results**, sorted by fit score, with: title, company, location, language of posting, fit score + one-line rationale, and the URL. Offer to run `/apply <url>` directly on any match.
