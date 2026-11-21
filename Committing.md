# Committing

Select **Local Changes** in the sidebar (`⌘1`). Files are split into **Unstaged** and **Staged** lists, each with a filter.

## Staging
- **Files:** double-click, the **Stage** / **Unstage** buttons, `⌘S`, or right-click. **Stage All** / **Unstage All**: `⌥⇧⌘S`.
- **Hunks and lines:** select lines in the diff and use Stage / Unstage / **Discard Changes…**.
- **Layouts:** View as Tree / List / Combined List, Hide Untracked Files, Show Ignored Files (via the list's menu).
- **Quick Look:** spacebar shows a side-by-side diff of the selected file.

## Discarding
Right-click ▸ **Discard Changes…** `⇧⌘D` restores files to their staged or committed state. Submodule changes have their own **Discard Submodule Changes…**. Discards can't be undone.

## Committing
1. Type a **subject**, plus an optional **description**.
2. Click **Commit N File(s)**, or **Commit and Push**.

- The subject field shows soft and hard length limits (default 50 / 70, see [Preferences](Preferences#commit)), and an optional page guide. Spell checking is on by default.
- **Recent commit messages:** the clock button next to the subject.
- **Amend** `⇧⌘A`: tick it to rewrite the last commit. The message loads for editing. Don't amend commits you've already pushed.
- The message box's menu offers **Generate commit message with <agent>** ([AI Features](AI-Features)) and **Run prepare-commit-msg hook**.
- Hooks run normally. Commits are signed when a GPG key is set in [Repository Settings](Repository-Settings). *Add Signed-off-by* and a commit template are also set there.
- If you haven't set a git identity, Fork warns you and offers **Setup identity for this repository**.

## Other file actions (right-click)
Open / Open With ▸ / External Diff `⌘D` / Show in Finder / **Blame/Timeline…** / **History…** / Ignore ▸ / LFS ▸ / **Stash N File(s)…** / Save as Patch… / Copy Path `⌘C` / Copy Full Path `⌥⌘C`.

**Ignore ▸** writes to `.gitignore`: *Ignore <file>*, *Ignore All .<ext> Files…*, *Ignore All Files in '<dir>'*, or *Custom Pattern…* (with a preview of matching files). If a repository has no `.gitignore`, **Repository ▸ Add .gitignore…** offers templates for common languages and IDEs.

## Diff view options
Toolbar toggles: Ignore whitespaces, Show invisible characters, Word wrap, Show entire file, Side by side diff, and fewer / more context lines. Jump between changes with `⌘↑` / `⌘↓`. Images can be compared side by side, with a **swipe** or with an **onion skin**. Binary files can be saved with **Save as…**.
