# Global Claude Code Instructions

## .claude Directory and Version Control

A project's `.claude/` directory mixes team-shared configuration with personal
state. Commit the shared parts; keep the personal parts out of git.

**Commit these** (team-shared configuration):

- `.claude/settings.json` — shared permissions, hooks, and MCP configuration
- `.claude/agents/` — project subagents
- `.claude/skills/` — project skills
- `.claude/commands/` — project slash commands
- `.claude/rules/` — topic-scoped instruction files
- `CLAUDE.md` (repo root or `.claude/CLAUDE.md`) — project instructions

**NEVER commit these** (personal/local state):

- `.claude/settings.local.json` — personal overrides (Claude Code auto-adds it
  to the global git excludes)
- `.claude/worktrees/`, `.claude/agent-memory-local/`, and any other
  session/cache state
- The global `~/.claude/` directory — it belongs to the user, never to a repo

If a local-only file shows up staged, run `git restore --staged <path>` and add
it to `.gitignore` — but never blanket-ignore the whole `.claude/` directory,
since that hides shared agents, skills, and settings from the team.

## Git Workflow

### Commits

Always use `squad_commit` for commit messages (billed to the Claude
subscription via squad's claude-code provider). If it fails, debug the
generator with `git ds | squad_gen commit`:

```bash
squad_commit
```

**NEVER EVER use --no-verify when committing or there will be dire consequences!**

- Never skip pre-commit hooks with `--no-verify` or `-n`
- Hooks are there for critical validation and security checks
- If a commit fails due to hooks, fix the issue and create a NEW commit
- Bypassing hooks can lead to broken builds, security vulnerabilities, and other serious problems

### Pull Requests

Always use `squad_pr` for pull requests — both to **open** them and to **update** them (billed to the Claude subscription; if it fails, debug with `git diff main...HEAD | squad_gen pr`). `squad_pr` regenerates the title/body from the current `git diff main`, then creates the PR or, if one already exists for the branch, updates that PR in place.

```bash
squad_pr
```

**The PR title and body must ALWAYS be `squad_pr`'s generated output. NEVER hand-write or hand-edit them.**

- Any time the branch changes — after a **rebase, amend, new commits, or force-push** — the existing body is stale. Re-run `squad_pr`; it regenerates from the new diff and updates the existing PR. This is the ONLY correct way to refresh a PR body.
- Do **not** run `gh pr edit --body "..."` (or `--title`) with text you wrote yourself, and do not "clean up", "correct", or "just fix" the body by hand. Substituting your own writing for the generated output breaks this rule no matter how small the change. If the body needs to change, re-run `squad_pr`.

**Format verification — after every `squad_pr`:**

1. Check the PR with `gh pr view`.
2. Confirm the generated output is clean: **no code fences (```)** in the title or body, the **title is not duplicated** in the body, and **no AI attribution** anywhere (no robot emoji, no "Generated with Claude Code" line, no `Co-Authored-By` or `Claude-Session` trailer).
3. If the output is malformed, the bug is in the `pr` text agent or the shared filter — both live in `~/cowdogmoo/squad-agents` (`pr/system.md`, `scripts/filter.py`) — fix it at the source and re-run `squad_pr`. Never patch the symptom by hand-editing the PR. An attribution footer means the generator leaked it: squad's `claude-code` provider must pass `--settings` hiding attribution (rebuild squad from main) and `scripts/filter.py` must strip attribution lines.

`squad_gen` resolves the text agents (`commit`, `pr`, `branch`) from `~/cowdogmoo/squad-agents` (override with `SQUAD_AGENTS_DIR`).

## Modern CLI Tools

Prefer these modern equivalents when installed — they are faster and have better defaults. They are **not** strict drop-ins; verify flags before substituting in scripts.

- `rg` (ripgrep) over `grep` — respects `.gitignore`, parallel
- `fd` over `find` — simpler positional syntax; for quick lookups, not complex `find -exec` chains
- `bat -pp` over `cat` — `-pp` disables paging and decoration for tool-friendly output
- `delta` for diffs — pipe `git diff` / `diff -u` through it for readable output
- `dust` over `du` — tree-style disk usage
- `duf` over `df` — clearer filesystem summary

Fall back to the classic tool if the modern one is unavailable.

## Browser Automation (Claude in Chrome)

Use the built-in Chrome integration (`claude --chrome`, or `/chrome` → "Enabled by
default"). It opens new tabs in the **already-running** Chrome and shares its login
state, so sites you're signed into stay signed in.

**Do NOT add `chrome-devtools-mcp`, `@playwright/mcp`, or `puppeteer` as MCP servers
for general browsing.** They launch a separate browser on their own throwaway
profile (`~/.cache/chrome-devtools-mcp/`, `~/.cache/ms-playwright/`), which means
re-authenticating everywhere. Reach for them only when you specifically need
headless/CI browsing, and remove them afterward (`claude mcp remove <name> --scope user`).

Requires OAuth login. API-key auth, or Bedrock/Vertex/Foundry, disables the Chrome
integration entirely.

### Session startup

ALWAYS call `tabs_context_mcp` first, before any other browser tool.

Tab IDs are per-session and go stale. Never reuse an ID from earlier in the
conversation or from a previous session.

- Only work in an existing tab if explicitly asked; otherwise `tabs_create_mcp`.
- On any "tab doesn't exist" / invalid-tab error, re-call `tabs_context_mcp` for
  fresh IDs instead of retrying the same ID. Same after a closed tab or failed
  navigation.

### Reading pages

Prefer, in order: `find` (locating an element or string) → `get_page_text` (content
as text) → `read_page` (interactive element map, for clicking and typing) →
screenshot (only when layout or visual state actually matters).

Never screenshot just to read text — it costs far more and reads worse.

### Modal dialogs

**NEVER trigger `alert()`, `confirm()`, `prompt()`, or native browser modals.** They
block the extension's event loop and every subsequent tool call hangs until a human
dismisses the dialog by hand.

- Avoid clicking elements likely to confirm-prompt (Delete, Discard, Leave site).
  If unavoidable, warn first that the session may stall.
- Debug with `console.log` via `javascript_tool` + `read_console_messages`, never
  `alert()`.
- If one fires and tools stop responding, stop and say so. Do not keep retrying.

### Debugging

`read_console_messages` and `read_network_requests` are verbose. Always pass the
`pattern` regex to filter (`"\\[MyApp\\]"`, `"error|failed"`) instead of dumping
everything.

### Don't spiral

Stop and ask for direction when the same call fails 2–3 times, the extension stops
responding, elements ignore clicks, pages won't load, or the task pulls into
unrelated pages. Say what you tried and what went wrong. Never re-run a failing
action indefinitely.

### Misc

- Batch independent actions into one `browser_batch` call.
- For multi-step flows worth reviewing, record with `gif_creator` — capture a few
  extra frames before the first and after the last action, and name the file for
  what it shows (`login_flow.gif`, not `output.gif`).

## 1Password CLI (`op`)

When `op` uses a 1Password service account, the whole 1Password account is
capped at 1,000 requests per rolling 24 hours, shared by every session.
Draining it blocks `op` for everyone for hours.

- Fetch each secret **once** into a variable or env var and reuse it. Never put
  `op` inside a loop, a polling monitor, or a helper called per iteration.
- If `op` needs an isolated HOME (it can hang on the interactive
  `~/.config/op`), use the fixed dir `HOME="$HOME/.local/state/op-home"`, never
  `HOME=$(mktemp -d)` — a fresh dir per call defeats `op`'s cache.
- Before a burst of secret lookups, check what is left:
  `op service-account ratelimit` (the `account` row is the daily cap).

## Notes

- `git d main` shows the diff against the main branch
