# Git Flow and Lean Branching

## Git Flow
Fork bundles git-flow (AVH edition).

- **Initialize:** **Repository ▸ Git Flow ▸ Initialize Git Flow…** sets the production and development branches, the feature, release and hotfix prefixes, and the version tag prefix. Fork creates the development branch if it's missing.
- **Start:** **Repository ▸ Git Flow ▸ Start Feature… / Start Release… / Start Hotfix…**, or a branch's **Git Flow ▸** submenu. You choose a name and a start point.
- **Finish:** right-click the feature, release or hotfix branch ▸ **Git Flow ▸ Finish <branch>…**. Options:

| Finish | Options |
|---|---|
| Feature | Delete branches, No fast-forward, Rebase before merging |
| Release | Delete branches, Back-merge master in develop, tag message |
| Hotfix | Delete branches, tag message |

- **Deinitialize Git Flow…** removes the `gitflow.*` settings from git config.
- Finishing needs a clean working tree ("Working tree contains unstaged changes. Aborting.").

## Lean Branching
Fork's lightweight alternative: short-lived branches off a single main branch.

1. Set the main branch in **Repository Settings ▸ General ▸ Lean Branching ▸ Main Branch**. It defaults to `develop` if Git Flow is set up.
2. Use the toolbar **Branch ▾** menu:

| Item | Does |
|---|---|
| Start Branch on '<main>'… | Creates a branch from main and checks it out |
| Sync '<branch>' (Rebase on '<main>') | Rebases the branch onto main, keeping merges (`--rebase-merges`). A sync interrupted by conflicts can be continued. |
| Finish (Merge into '<main>')… | Checks out main and merges the branch |

A no-fast-forward option for Finish is stored per repository (`lean_branching_no_fast_forward`; see [Files and Configuration](Files-and-Configuration)).
