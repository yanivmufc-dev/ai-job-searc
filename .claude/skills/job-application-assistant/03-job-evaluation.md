# Job Evaluation — Fit Scoring Framework

Used by `/scrape` (to rank postings) and `/apply` (to decide whether to proceed and how to frame the application).

## Criteria (score each 1–5, then weight)

| Criterion | Weight | What to check |
|---|---|---|
| Skills match | 30% | Required vs. candidate's verified skills (`01-candidate-profile.md`) |
| Experience level | 20% | Seniority of posting vs. candidate's track record |
| Career-direction alignment | 20% | Does this move the candidate toward their stated target roles / energizing work? |
| Location & work-mode fit | 15% | On-site / hybrid / remote, commute, relocation willingness |
| Culture & company signals | 15% | Company size, sector, stated values vs. candidate's preferences |

## Output

For each posting, produce: an overall score (1–5 or %), a one-line rationale, and — for borderline cases — what would need to be true for it to be a strong match (useful input for `/upskill`-style gap analysis later).

## Motivation filters

Before recommending a posting highly, check it against what energized/drained the candidate in past roles (see `01-candidate-profile.md`). A high skills-match score on work the candidate found draining should be flagged, not just ranked by raw match.
