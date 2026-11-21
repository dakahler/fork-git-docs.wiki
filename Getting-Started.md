# Getting Started

## Opening repositories
| Action | Where |
|---|---|
| Open an existing repository | **File ▸ Open…** `⌘O`, or drag a folder onto Fork |
| Clone | **File ▸ Clone…** `⇧⌘N`. See [Remotes](Remotes#clone) |
| Create a new repository | **File ▸ Create New Local Repository…** (Fork won't create one in your home folder or inside an existing repo) |
| Reopen a recent one | **File ▸ Open Recent**, Quick Launch, or the Repository Manager |

## Window layout
- **Sidebar**: *Local Changes* (count of changed files), *All Commits*, then sections for Worktrees, Branches, Remotes, Tags, Stashes and Submodules. The **Filter** field narrows the list. Folders (`feature/…`) collapse.
- **Main area**: the commit list with its graph, or the staging view when *Local Changes* is selected.
- **Details pane**: the selected commit's **Commit** (summary), **Changes** and **File Tree** tabs. Hide it with `⇧⌘D`.
- **Toolbar**: Quick Launch, Fetch / Pull / Push, Stash ▾, Branch ▾, Open in ▾, Workspaces ▾, and the Activity Manager (running and finished git jobs, with cancel).

`⌘1` shows uncommitted changes, `⌘2` shows all commits and `⌘0` jumps to HEAD.

## Tabs and windows
Every repository opens in a tab. **File ▸ New Tab** `⌘T`, **Restore Closed Tab** `⇧⌘T`. Right-click a tab for Close Tab, Close Other Tabs and Move Tab to New Window. Worktrees and fresh clones open in new tabs. An optional `*` marks tabs with uncommitted changes (see [Preferences](Preferences)).

## Repository Manager
The first tab lists recent repositories and the repositories found in your **source code folders** (set in [Preferences](Preferences)). Select one to see its changed-file count, size, commit count, first and last commit dates, and remotes. Right-click for Open, Show in Finder, Rename and Rescan Repositories…. Removing a repository from the list leaves it on disk.

## Workspaces
A workspace is a named set of open tabs. Use the **Workspaces ▾** toolbar menu to switch, **Save as Workspace…** or **Configure…** (in names, `/` creates folders). Right-click a repository to **Move to Workspace**.

## Quick Launch (`⌘P`)
A command palette. Type to filter recent repositories and commands, e.g. *Checkout Branch*, *Create Branch…*, *Merge…*, *Rebase…*, *File History…*, *Blame…*, *Create Pull Request on 'origin'*, *Git LFS: Lock*, *Switch Workspace*, *Repository Statistics…*. `⌘B` opens it ready to check out a branch. Custom commands appear here too.
