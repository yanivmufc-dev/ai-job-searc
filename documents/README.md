# Documents folder

Drop your career source materials here before running `/setup` (Path A — documents folder). This is the richest input path: the more material you provide, the sharper the tailored output.

## Layout

- `cv/` — your master CV (PDF or `.tex`)
- `linkedin/` — LinkedIn profile export (PDF — Settings → "Get a copy of your data")
- `diplomas/` — degree certificates, transcripts, course/certification certificates
- `references/` — reference letters
- `applications/` — past application records, one folder per application: `<company>_<role>/` containing the CV, cover letter, and job posting you used last time

## Notes

- `/setup` reading this folder is **idempotent** — safe to re-run as you add more material; it merges new information rather than overwriting.
- Files here are your personal data — consider whether you want them committed to a remote repository (you may prefer to `.gitignore` this folder's contents beyond the `README.md`).
