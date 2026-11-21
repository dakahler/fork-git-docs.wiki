# Remotes

## Fetch, Pull, Push
| | Dialog | Quick (no dialog) | Options |
|---|---|---|---|
| **Fetch** | `⇧⌘F` | `⌥⇧⌘F` | Remote, *Fetch all remotes*. Always prunes. Tags are included if set in Preferences. |
| **Pull** | `⇧⌘L` | `⌥⇧⌘L` | Remote branch, *Rebase instead of merge*, *Stash and reapply local changes* |
| **Push** | `⇧⌘P` | `⌥⇧⌘P` | Branch, destination (*default* or *new* remote branch), *Create tracking reference* `U`, *Push all tags* `T`, *Force push* `F` (uses `--force-with-lease`) |

The toolbar has Fetch / Pull / Push buttons. Dialogs remember their last options. Letters shown in checkbox tooltips toggle them from the keyboard.

From the sidebar:
- **Pull '<upstream>'** on the current branch.
- **Pull into '<current>'…** on a remote branch, to pull that branch into the current one.
- **Push to '<remote>'…** on any branch or tag.
- Multi-select branches, then **Push N Branches**.

**Automatic fetch:** Fork fetches in the background (Preferences ▸ General). Untick **Fetch <remote> automatically** in a remote's menu to skip that remote. This writes `remote.<name>.disableimplicitfetch = true` to the repository's git config.

## Managing remotes
Right-click a remote: **Fetch**, **Edit…** (name, URL), **Delete…**, **View on <host>**, **Add New Remote…**. The add and edit dialogs have **Test Connection**. They can also switch between HTTPS and SSH URLs, and sync submodule URLs.

## Pull requests
With a GitHub, GitLab, Bitbucket, Azure DevOps or Gitea remote, the branch menu and Quick Launch offer **Create Pull Request on '<remote>'** and **Push and Create Pull Request…**. These open the host's web page.

## Clone
**File ▸ Clone…** `⇧⌘N`: enter a URL and a location, or pick from a connected account's **Your Repositories** / **Starred** lists. **Test Connection** checks access first. Submodules are cloned recursively. The new repository opens in a tab.

Clone links on websites can also open Fork. See [Command Line and URLs](Command-Line-and-URLs).
