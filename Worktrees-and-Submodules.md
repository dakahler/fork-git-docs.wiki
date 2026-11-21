# Worktrees and Submodules

## Worktrees
| Action | How |
|---|---|
| Create | **Repository ▸ New Worktree…** or toolbar **Branch ▾**: choose a start point, a new branch name and a location (default `<repo>-worktrees/`) |
| From an existing branch | Branch ▸ **Checkout as Worktree…** (works for remote branches too) |
| Open | Worktrees section ▸ **Open '<name>'**. Worktrees open as tabs. |
| Other | **Show in Finder**, **Copy Path**, **Delete '<name>'…** |

Deleting a branch can also delete its worktree. Branches checked out in another worktree show **Open '<worktree>' Worktree** instead of Checkout.

## Submodules
Submodules are listed in the sidebar and shown in diffs as commit changes.

| Action | How |
|---|---|
| Add | Submodules ▸ **Add New Submodule…**: repository URL and folder, optionally *Fetch submodules recursively* |
| Update | **Update '<path>'** or **Update Submodules** |
| Open | **Open '<path>'** (as a tab), **Open Submodule in New Tab** from file lists, Open in Terminal / Reveal in Finder |
| History | **History…** |
| Discard changes | Local Changes ▸ **Discard Submodule Changes…** |
| Delete | **Delete '<path>'…** (deinit and remove) |

With *Update submodules automatically on checkout* (on by default), Fork runs `git submodule update --init --recursive` after checkout, pull, merge, rebase and reset.
