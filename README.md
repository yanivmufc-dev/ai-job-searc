# AI Job Search — Israel Edition

A Claude Code-powered job application assistant tailored for the **Israeli job market** — including local boards (AllJobs, Drushim, LinkedIn Israel) and global/remote roles relevant to Israeli candidates. Inspired by [MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search), adapted for Hebrew/English bilingual workflows and local hiring culture.

## What this is

A structured workflow that turns Claude Code into a full-stack job application assistant:

```
/setup          /scrape              /apply <url>
  |                |                     |
  v                v                     v
Fill in        Search Israeli +      Evaluate fit
your profile   global job boards     Score & recommend
  |                |                     |
  v                v                     v
Profile        Present matches       Draft CV + Cover Letter
files ready    with fit ratings      (Hebrew + English, tailored)
                   |                     |
                   v                     v
               Pick a match          Reviewer agent critiques
               -> /apply             -> Revise -> Final output
```

## What makes this edition different

- **Bilingual output (Hebrew / English).** CVs and cover letters can be tailored in either language depending on the target employer, with attention to Hebrew RTL formatting and local conventions (no photo by default for tech roles, different date/address conventions, etc.).
- **Israeli + global targeting.** Search both local boards (AllJobs, Drushim, LinkedIn Israel, JobMaster) and international/remote postings that accept candidates based in Israel.
- **Local hiring culture.** Cover letter framing, interview prep, and salary expectations are adapted to Israeli norms (direct communication style, reserve duty mentions where relevant, typical negotiation patterns, etc.).

## Prerequisites

- [Claude Code](https://claude.com/claude-code) (CLI)
- Python 3.10+
- A LaTeX distribution (`lualatex` + `xelatex`) if you want compiled PDF output — [TeX Live](https://tug.org/texlive/) or [MiKTeX](https://miktex.org/)

## Quick start

```bash
claude
# Then inside Claude Code:
/setup
```

`/setup` walks you through building your profile — either from existing documents (CV, LinkedIn export, diplomas) placed in `documents/`, by pasting a CV directly, or through an interview. See `documents/README.md` for the expected layout.

```bash
/scrape   # search Israeli + global job boards, ranked by fit
/apply <url-or-pasted-job-description>   # full evaluate -> draft -> review -> revise pipeline
```

## File structure

```
ai-job-searc/
├── CLAUDE.md                          # Candidate profile + workflow rules
├── .claude/
│   ├── commands/
│   │   ├── setup.md                   # /setup onboarding
│   │   ├── scrape.md                  # /scrape job search
│   │   └── apply.md                   # /apply drafter-reviewer pipeline
│   └── skills/
│       ├── job-application-assistant/ # Profile, evaluation criteria, templates
│       └── job-scraper/               # Job board search orchestration (IL + global)
├── documents/                         # Source materials for /setup (CV, LinkedIn, diplomas...)
├── cv/                                # CV templates (Hebrew + English)
├── cover_letters/                     # Cover letter templates (Hebrew + English)
└── job_search_tracker.csv             # Application tracking spreadsheet
```

## Status

This is a fresh fork-in-progress. Run `/setup` to populate your profile, then `/scrape` and `/apply` to start applying.

## License

MIT
