# Branches and Tags

## Branches
| Action | How |
|---|---|
| Create | **Repository ▸ New Branch…** `⇧⌘B`, toolbar **Branch**, or right-click a commit or branch. *Check out after create* is on by default. The last prefix used (e.g. `feature/`) is prefilled. |
| Check out | Double-click a branch, **Checkout…** in its menu, or `⌘B` (Quick Launch) |
| Check out a remote branch | Double-click it to create a local tracking branch |
| Check out as worktree | **Checkout as Worktree…**. See [Worktrees](Worktrees-and-Submodules) |
| Rename | **Rename…**, optionally also renaming the remote branch |
| Delete | **Delete…**, optionally also deleting the remote branch and the branch's worktree. Multi-select to delete several. **Select Stale Local Branches** (Branches header menu) finds old ones. |
| Set upstream | **Tracking ▸** pick a remote branch, or **Remove tracking reference** |
| Fast-forward | **Fast-Forward to '<upstream>'**. Works on branches that aren't checked out. Multi-select: *Fast-Forward N Branches to Their Upstreams*. |
| Copy name | **Copy Branch Name** `⌘C` |

**Local changes when switching branches:** if they would be overwritten, Fork stashes them, switches, and reapplies them automatically ("Autostash"). For a commit checkout the dialog offers *Don't change* / *Stash and reapply* / *Discard*.

**Checkout and Sync** checks out a branch and brings it up to date in one step, choosing Fast-Forward, Rebase, Merge or Reset.

**Sorting:** right-click the Branches, Remotes or Tags header to choose Alphabetically, …master and folders on top, Alphabetically backward, or Recently used.

Branch names are validated against git's rules. You can choose a replacement for spaces typed in branch names (`-` or `_`) in [Preferences](Preferences).

## Tags
| Action | How |
|---|---|
| Create | **Repository ▸ New Tag…** `⇧⌘G` or right-click a commit. Add a message to make an annotated tag. Tick **Push** to push it straight away. |
| Show | **Show Tag Details…** |
| Push | **Push to 'origin'…** / **Push to '<remote>'**, or tick *Push all tags* in the Push dialog |
| Check out | **Checkout Commit…** (detached HEAD) |
| Delete | **Delete…**, optionally *Delete tag from remote repositories*. Multi-select to delete several. |
