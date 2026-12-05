# solar-quote-form-data: notes for agents

Public repo. Proposal for a solar quote request form plus a Python checker that cleans, flags and dedupes submissions. Everything here is public: use only fake data (555-01xx phones, example.com emails, made-up addresses) and no personal or company-internal details. Workspace rules and folder layout: ../AGENTS.md. Layout: `src/` the checker, `tests/`, `data/` sample CSV, `docs/` proposal page.

## Commands

| Task | Command |
|---|---|
| Check the sample data | `python3 src/quote_check.py data/sample_submissions.csv` (JSON to stdout, summary to stderr) |
| Write output to a file | `python3 src/quote_check.py data/sample_submissions.csv -o checked_submissions.json` (git-ignored) |
| Tests | `python3 -m unittest discover tests` (8 tests) |
| Claude skill | `/check-quotes` runs the script and reports its findings |

Expected summary for the sample file: `8 submissions: 4 clean, 2 likely duplicates, flags {'invalid_email': 1, 'invalid_phone': 1, 'outside_service_area': 1}`. If that changes, either the data or the logic changed on purpose; update README and tests together.

## Rules

- Python 3.9+, standard library only. No 3.10+ syntax (macOS system Python is 3.9).
- Output must stay deterministic: the same CSV gives byte-identical JSON. `processed_at` only appears with `--now`.
- Duplicates are linked (`duplicate_of`, `matched_on`), never merged or deleted.
- A Claude Code PostToolUse hook (`.claude/settings.json`) runs the unit tests after every edit to a `.py` file and reports failures back. Keep the tests fast and passing.
- `docs/index.html` is the proposal page (GitHub Pages from `/docs`): one self-contained file, no external dependencies.

## Downstream consumer

`../podio-lab/tools/import_quotes.py` runs this script and reads `records[]` fields `submission_id`, `first_name`, `last_name`, `email`, `phone`, `street`, `city`, `state`, `zip`, `source`, `received_at`, `flags`, `duplicate_of`. `submission_id` is its Podio external_id, so changing the ID formula creates duplicate Podio items. Renaming or removing these fields breaks that import.
