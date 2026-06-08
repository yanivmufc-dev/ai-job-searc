---
description: Build or update your candidate profile (CLAUDE.md + skill files) from documents, a pasted CV, or an interview
---

# /setup

Build the candidate's profile so the rest of the workflow (`/scrape`, `/apply`) has real material to work with.

## Steps

1. **Detect available input.**
   - If `documents/` contains files (CV PDF, LinkedIn export, diplomas, references, past applications), prefer **Path A: documents folder**.
   - Otherwise, ask the candidate whether they'd like to **Path B: paste a CV** directly in chat, or **Path C: walk through an interview**.

2. **Path A — documents folder.** Read every file in `documents/` (see `documents/README.md` for expected layout). Extract: roles, employers, dates, achievements, education, certifications, languages, skills. This step is idempotent — safe to re-run as the candidate adds material.

3. **Path B — pasted CV.** Parse the pasted text into the same structured fields as Path A.

4. **Path C — interview.** Ask focused questions, one topic at a time:
   - Target roles & industries
   - Education & certifications
   - Work history (employer, title, dates, what they actually did, measurable achievements)
   - Skills, in context ("how/where did you use X", not just a list)
   - Languages (Hebrew/English/others, proficiency)
   - What energized them / drained them in past roles (for latent career-path discovery)
   - Location & relocation / remote preferences
   - Whether to mention military/national service, and how

5. **Write the results** into `CLAUDE.md` and the relevant files under `.claude/skills/job-application-assistant/`. Never overwrite existing detail — merge and ask before replacing anything substantive.

6. **Search configuration** (`/setup --section search` re-runs just this part): ask which roles to target, which Israeli boards to search (AllJobs, Drushim, LinkedIn Israel, JobMaster, ...), which global/remote boards, locations, and output-language preference (Hebrew / English / both).

7. **Confirm** with the candidate before finishing — show a summary of what was captured and ask if anything is missing or wrong.
