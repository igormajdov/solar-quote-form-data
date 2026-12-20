# solar-quote-form-data: notes for agents

> **Several AI agents share this repository.** Read "Working with several AI agents" at the end of this file before you change anything.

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

## Working with several AI agents

Shared multi-agent standard v1 (2026-12-20). The same section is in every one of the owner's repositories, so an agent that learns it once can work anywhere.

This repo is shared by Claude, Codex (ChatGPT), Grok, Cursor and any other agent the owner starts. **This file is the one source of rules.** CLAUDE.md, GROK.md and similar files only point here. If a tool-specific file disagrees with this one, this one wins.

**Lanes, not walls.** There are no fixed lanes here. A change to the output fields listed under Downstream consumer needs a linked pull request in podio-lab. Any agent may pick up any task the owner gives it.

### Before you start

1. Run `git fetch origin` and branch from the latest `origin/main`. Look at open pull requests and issues for work on the same files.
2. Claim the work before editing: comment on the issue (open one if there is none) with `CLAIM | agent | task | branch | files`. Name the agent even though every agent uses the same GitHub login. If another agent has an open claim or open pull request on the same files, do not start; ask the owner.
3. Use one branch per change, named `<agent>/<issue>-<short-name>`, for example `claude/12-login-screen` or `codex/fix-export-crash`. Never commit straight to `main`.

### While you work

- Keep the change small and inside the files you claimed. No unrelated reformatting. Never rewrite or force-push another agent's branch.
- Do not keep progress notes in a shared status or handoff file; two agents editing it at once collide. Status goes in the pull request description and on the issue.

### When you finish

1. Open one pull request per change against `main` and fill in the template: which agent, what changed, how you tested it, what is left.
2. Run the checks below and say in the pull request which passed, failed or were skipped.
   - `python3 -m unittest discover tests` (also runs in GitHub Actions on every pull request)
   - `python3 src/quote_check.py data/sample_submissions.csv` still prints the expected summary above
3. Leave the pull request for the owner. An agent never approves or merges its own pull request. A review by another agent is advice, not approval; Codex reviews only when someone comments `@codex review`.
4. Comment on the issue when you stop (done, blocked or handed back) and release the claim.

### Releases and rollback

- When `main` is in a good state and the owner asks, tag it with an annotated tag `stable-YYYY-MM-DD` (add `-2` for a second one that day) and publish a GitHub Release from it that says what is in it and which checks passed.
- To go back, follow [ROLLBACK.md](ROLLBACK.md): a normal pull request that restores the files from a tag. Never force-push, and never move or delete a tag.

### Never without the owner's OK at the time

- Merge or push to `main`, force-push, or delete branches or tags.
- Deploy, publish or release anything (GitHub Pages serves `docs/` from `main`).
- Start paid builds or anything else that spends money.
- Change repository settings, secrets, branch protection, Actions permissions or webhooks.
- Contact anyone, post publicly, or paste private repository content into an outside tool or model that the owner has not set up.
- Commit secrets, tokens, `.env` files, or personal or customer data.

Agents work only when the owner starts them. No scheduled or always-on agent runs unless the owner turns them on.
