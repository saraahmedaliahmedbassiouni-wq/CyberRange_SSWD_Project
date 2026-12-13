# Security review reports

The GitHub Actions workflow writes `security-review.md` and `security-review.json` here for each non-draft pull request and uploads them as the `security-review-report` artifact.

No report is pre-filled in this ZIP: a real report must be generated from an actual pull-request diff. Do not treat a placeholder or a manually fabricated report as a scanner run.
