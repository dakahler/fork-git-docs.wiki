# Command Line and URLs

## `fork` command
Install it with **Preferences ▸ Integration ▸ Install Command Line Tools**. This creates `/usr/local/bin/fork` and asks for an admin password if needed.

| Command | Does |
|---|---|
| `fork` / `fork open` | Open the current repository in Fork |
| `fork status` / `fork commit` | Open it in the Local Changes (commit) view |
| `fork log` | Open it in the commit list |
| `fork log -- <path>` | Open the file history window for `<path>` |
| `-C <dir>` / `--git-dir=<dir>` | Use another directory |
| `--help`, `--version` | Help / CLI version |
| `--verbose` | Show how the CLI reaches Fork |

The CLI talks to a running Fork and starts Fork if it isn't running.

## URL schemes
| URL | Opens |
|---|---|
| `x-github-client://openRepo/<url>` | Clone dialog with `<url>` filled in (GitHub's "Open with GitHub Desktop") |
| `sourcetree://cloneRepo?cloneUrl=<url>` | Clone dialog with `<url>` filled in (Bitbucket's "Clone in Sourcetree") |

Fork handles these when it's set as the default app for them (**Preferences ▸ Integration ▸ Default GitHub Tool / Default Bitbucket Tool**). `forkapp://` is only used for account sign-in callbacks.

Fork also opens folders dropped onto its Dock icon or opened with **Open With ▸ Fork**.
