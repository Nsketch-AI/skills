# Nsketch Skills — Agent Rules

Skills use the Nsketch MCP tools when the session has them (the Claude Code plugin bundles the server at `https://nsketch.ai/api/mcp`), and otherwise the `nsketch` CLI. **Do not call the Nsketch API directly with curl.** The CLI handles auth, uploads, polling, and output formatting.

## Global rules

1. **Bootstrap first.** If `nsketch` is not on PATH: `npm install -g @nsketch/cli`. Verify auth with `nsketch auth status --json`; if not authenticated, ask the user to run `nsketch auth login` (opens a browser) — never attempt to log in for them.
2. **Always use `--json`** so output is parseable, and prefer `--wait` for async generations so the CLI handles polling — avoid the two-step submit → status pattern unless the job takes many minutes (motion transfer).
3. **Local files are fine.** Media flags (`--image`, `--video`, `--audio`) accept local paths and auto-upload. Don't pre-upload unless you need the URL for something else.
4. **Credits are real money.** Don't pre-estimate cost or silently pick expensive models. If the user asks for something clearly heavy (many videos, long durations), confirm before submitting. On an insufficient-credits error, tell the user and stop — don't retry.
5. **Don't narrate polling.** Submit, wait, then present the result URL(s).
6. **On `Session expired` / `Not authenticated`**: ask the user to run `nsketch auth login`, then retry once.
7. **Model choice**: `nsketch models list --json` is the source of truth. Skill decision trees are mappings, not the database.
