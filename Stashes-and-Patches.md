# Stashes and Patches

## Stashes
| Action | How |
|---|---|
| Save | **Repository ▸ Save Stash…** `⇧⌘H` or the toolbar **Stash** button. Optional message. *Stage new files* includes untracked files. |
| Quick stash | `⌥⇧⌘H` (no dialog) |
| Stash selected files | Right-click files in Local Changes ▸ **Stash N File(s)…** |
| Save snapshot | Toolbar **Stash ▾ ▸ Save Snapshot…**: saves a stash but **keeps** your changes in the working directory |
| Apply | Right-click a stash ▸ **Apply…**. *Delete stash after applying* makes it a pop. Fork restores the index if it can and falls back without it on conflicts. |
| Rename | **Rename…** (experimental) |
| Delete | **Delete…**. Multi-select to delete several. |
| Recent stashes | Toolbar **Stash ▾** lists them |

Stashes also appear in the commit list. Hide them with **View ▸ Hide Stashes in Commit List**.

## Patches
| Action | How |
|---|---|
| Save a commit as a patch | Commit ▸ **Save as Patch…** |
| Save several commits | Select a range ▸ **Save Commit Range as Patch…** |
| Save uncommitted changes or a stash | File or stash ▸ **Save as Patch…** |
| Copy as patch | Select diff lines ▸ **Copy as Patch** |
| Apply a patch | **Repository ▸ Apply Patch…**, from a file or the clipboard. Option: *Create commit*. Fork checks first whether the patch applies cleanly. |
