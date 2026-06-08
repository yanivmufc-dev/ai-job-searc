---
name: job-application-assistant
description: Evaluate job fit and draft tailored CVs and cover letters (Hebrew/English) for the Israeli job market, based on the candidate's verified profile.
---

# Job Application Assistant (Israel edition)

This skill backs the `/apply` command. It holds the candidate's profile, evaluation criteria, writing style, and templates.

## Files

- `01-candidate-profile.md` — education, experience, skills (filled in by `/setup`)
- `02-writing-style.md` — tone, structure, do's and don'ts (Hebrew + English)
- `03-job-evaluation.md` — scoring framework for job fit
- `04-cv-templates.md` — CV structure + tailoring rules (bilingual)
- `05-cover-letter-templates.md` — cover letter templates (bilingual)
- `06-interview-prep.md` — STAR examples + interview framework

## Core rule

**Verify every claim.** Before including any skill, achievement, or responsibility in a draft, confirm it appears in `01-candidate-profile.md` or was explicitly stated by the candidate in the current conversation. If it isn't there, ask — don't invent.

## Israeli-market adaptations

- Default CV format: no photo, no marital status / date of birth (standard for tech & most modern sectors).
- Cover letters: shorter and more direct than US-style letters; lead with the concrete value the candidate brings, not a generic introduction.
- Mentioning military/national service (צה״ל / שירות לאומי) is the candidate's choice — ask before including it, and only describe it in terms of transferable skills/responsibilities.
- When drafting in Hebrew, watch RTL layout in any compiled output (dates, numbers, mixed Hebrew/English terms).
