# History and Search

## Commit list
**All Commits** (`⌘2`) shows the graph of all branches, remotes, tags and stashes. Branch and tag labels appear on commits. Hover a commit for a details tooltip.

**View menu:**
| Option | Effect |
|---|---|
| Hide Tags / Hide Stashes in Commit List | Remove those labels or rows |
| Show Lost Commits (Reflog) `⇧⌘.` | Include commits that are only reachable from the reflog |
| Collapse All Merges (First Parent only) | Show first-parent history |
| Filter by Active Branch `⇧⌘A` | Show only the current branch's history |
| Show HEAD `⌘0` | Scroll to HEAD |

**Branch filters:** in the sidebar, use a branch's filter/eye icons to show only, or hide, chosen branches. **Pin** keeps a branch at the top. Commit order (date or topological) is set in [Preferences](Preferences).

## Commit details
Select a commit to see the **Commit** tab (author, refs, SHA, parents, message), the **Changes** tab and the **File Tree** tab (the repository at that commit). **Open in Separate Window** pops the details out.

**Commit context menu:** Checkout Commit…, Cherry-pick…, Revert…, Reset '<branch>' to Here…, Merge / Rebase / Interactive Rebase options, New Branch / New Tag, Save as Patch…, **Compare to Local Changes**, Copy Commit SHA `⌘C`, Copy Commit Info `⌥⌘C`, Code Review with AI. Select two commits to see the diff between them.

## Search
Use the sidebar's search tab to search commits by **Commit Message**, **Author**, **Path** or **Diff Content**, across the **Repository** or the **Current Branch** only.

## File history and blame
- **History…** (right-click a file, or Quick Launch *File History…*) shows every commit that changed a file or folder.
- **History for Selected Lines** (right-click selected diff lines) shows the commits that touched those lines.
- **Blame/Timeline…** annotates each line with its last change. This works for text files only.
- **Reset File to ▸ State at Commit… / State Before Commit…** restores one file from history.

## Bisect
**Repository ▸ Bisect** starts a bisect and shows a bar: "Mark current commit as good or bad and checkout another". Use **Bad** / **Good** until Fork finds the first bad commit. **Abort** ends the bisect (`git bisect reset`).
