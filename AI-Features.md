# AI Features

Fork uses AI coding agents already installed on your Mac. It has no API keys or settings of its own.

| Agent | Looked for at | Fork runs |
|---|---|---|
| Claude Code | `/opt/homebrew/bin/claude`, `/usr/local/bin/claude`, `~/.local/bin/claude` | `claude -p "<prompt>"` |
| Codex | `/opt/homebrew/bin/codex`, `/usr/local/bin/codex`, `~/.local/bin/codex` | `codex exec "<prompt>"` |
| Cursor | `~/.local/bin/cursor-agent`, `~/.local/bin/agent`, `/opt/homebrew/bin/agent`, `/usr/local/bin/agent` | `cursor-agent -p --trust "<prompt>"` |

The agent runs in the repository folder. Only installed agents appear in menus.

## Generate commit message
In the commit message box's menu: **Generate commit message with <agent>**. The prompt covers the staged changes (plus the last commit when *Amend* is ticked) and asks for a subject within your length limits, wrapped at the page guide.

## Code review
**AI ▸ Code Review with <agent>…** on a branch, a commit or a selected commit range. The result opens as formatted Markdown in its own window, and a notification tells you when it's done.

## Customising the prompts
**Preferences ▸ Integration ▸ Edit Request…** (one for each feature). **Reset to Default** restores the original.
| Prompt | Variables |
|---|---|
| Commit message | `${target}`, `${lowLimit}`, `${highLimit}`, `${guideLine}` |
| Code review | `${target}` (the commit range, e.g. `` `abc123..def456` ``) |
