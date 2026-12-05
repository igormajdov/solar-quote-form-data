# Claude Code notes

## Advisor and subagents

- Fable is the advisor (`.claude/settings.json`; the main model stays whatever `/model` picks, normally Opus). Consult the advisor before locking in a plan, when the same error shows up a second time, and before calling any task done.
- Send file searches and "where is X" questions to the `search` subagent (Haiku, read-only) instead of reading many files in the main session.
- After code changes, run the `test-runner` subagent (Haiku); it reports only failures.
