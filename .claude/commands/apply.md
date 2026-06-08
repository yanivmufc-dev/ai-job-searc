---
description: Run the full evaluate -> draft -> review -> revise pipeline for a single job posting
---

# /apply <url-or-job-description>

Run the drafter-reviewer application pipeline for one posting.

## Steps

1. **Parse the posting.** Fetch the URL, or use the pasted job description if the URL can't be retrieved. Extract: role, employer, requirements, language of the posting, location/remote policy.

2. **Evaluate fit** against the candidate's profile (`CLAUDE.md` + skill files): skills match, experience level, culture, location, career alignment. Tell the candidate the score and the rationale before drafting — give them a chance to skip if it's a poor fit.

3. **Choose output language(s).** Default to matching the posting's language (Hebrew or English); ask if the candidate wants both, or a different choice.

4. **Draft** a tailored CV and cover letter:
   - Pull only from verified profile material — never invent skills or achievements.
   - Reframe existing experience toward this posting's keywords and priorities.
   - Apply Israeli-market conventions (see `CLAUDE.md` operating principles): no photo for tech roles, direct/concise cover-letter tone, optional national-service mention per candidate preference.

5. **Spawn a reviewer pass** (fresh context): research the company, critique the drafts for missed keywords, weak framing, generic language, and cultural mismatches (including Hebrew phrasing/register if applicable).

6. **Revise** based on the critique.

7. **Compile and inspect** (if using LaTeX templates): render to PDF with `lualatex`/`xelatex`, read the rendered pages, and iterate on layout until the CV is exactly 2 pages and the cover letter exactly 1 page, with correct RTL rendering for Hebrew content.

8. **Present the final output** with a verification checklist confirming every claim traces back to the candidate's actual profile, and log the application in `job_search_tracker.csv`.
