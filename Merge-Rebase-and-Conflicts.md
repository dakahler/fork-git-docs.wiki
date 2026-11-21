# Merge, Rebase and Conflicts

Before merging, rebasing, cherry-picking or reverting, the dialog predicts the outcome: "…can be done without conflicts" or "…will cause conflicts".

## Merge
Right-click a branch ▸ **Merge into '<current>'…** (or Quick Launch *Merge…*). **Merge Type**:
| Type | git |
|---|---|
| Default | Fast-forward if possible |
| No Fast-Forward | Always create a merge commit (`--no-ff`) |
| Squash | `--squash` |
| Don't Commit | `--no-commit` |

A repository can default to no-fast-forward ([Repository Settings](Repository-Settings)).

## Rebase
- Right-click a branch ▸ **Rebase on '<branch>'…** rebases the current branch onto it.
- Right-click a commit ▸ **Rebase '<current>' to Here…**.

Options: *Stash and reapply local changes*, *Update dependent branches* (`--update-refs`).

## Interactive rebase
Right-click a commit ▸ **Interactively Rebase '<branch>' to Here…**, or a branch ▸ **Interactively Rebase on…**. The dialog lists the commits with a command for each: **Pick, Reword, Edit, Squash, Fixup, Drop**, plus Move up / Move down. Options: *Backup current state with temporary branch*, *Update dependent branches*. Cancel leaves the repository unchanged.

Quick actions without the full dialog, from the commit menu's **Interactive Rebase ▸**: Reword Message…, Edit…, Squash into Parent…, Fixup into Parent…, Drop….

## Cherry-pick and revert
- **Cherry-pick Commit…**: options *Commit the changes* and *Append origin to commit message* (`-x`).
- **Revert Commit…**: *Commit the changes*.
- For merge commits, choose the parent (mainline).

## Reset
Right-click a commit ▸ **Reset '<branch>' to Here…**:
| Mode | Effect |
|---|---|
| Soft | Keep all changes, staged |
| Mixed | Keep all changes, unstaged |
| Hard | Discard all local changes |

## Conflicts
When an operation stops on conflicts, the Local Changes view shows a banner with **Abort** and **Continue**, and the conflicted files.
- Open a conflicted file in the built-in **merger**: *Local* and *Remote* panes above the result, arranged horizontally or vertically. Pick blocks from either side.
- **Resolve Using 'Mine' / 'Theirs'** resolves a whole file.
- An external merge tool can be used instead (Preferences ▸ Integration).
- Once every file is resolved and staged, commit or continue.
- **Abort** returns the repository to its previous state (`--abort`).
