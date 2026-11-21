# Git LFS

Fork bundles git-lfs. LFS pointer files are shown as their real content in diffs, including images.

**Repository ▸ Git LFS:**
| Item | Does |
|---|---|
| Initialize Git LFS | Sets up LFS in the repository (shown when needed) |
| Track… | Adds patterns (one per line) to `.gitattributes`, with a preview of the matching files |
| Status (Locks)… | Lists LFS files and locks |
| Fetch… / Pull… | `git lfs fetch` / `git lfs pull` from a remote |
| Prune | Deletes old local LFS objects |

**File context menu ▸ LFS:** *Track <file>*, *Track All .<ext> Files…*, *Custom Pattern…*, **Lock**, **Unlock**. Quick Launch has *Git LFS: Lock / Unlock*, and Force LFS Unlock is available for locks held by others. Locking needs a server that supports the LFS locking API.
