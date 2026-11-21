# Preferences

**Fork ▸ Settings…** `⌘,`. The *Key* column is the `com.DanPristupov.Fork` defaults key, for scripting or troubleshooting.

## General
| Setting | Default | Key |
|---|---|---|
| Appearance: System / Light / Dark | System | `theme` |
| Diff font | system | `diffFontName`, `diffFontSize` |
| Space character in branch names: `-` / `_` | `-` | `spaceCharacter` |
| Sort commits: By date / Topologically | Topologically | `useTopologicalCommitOrder` |
| Fetch remotes automatically | on | `fetchRemotesAutomatically` |
| Always include tags into fetch | off | `fetchAllTags` |
| Automatically push on commit | off | `pushAutomacicallyOnCommit` |
| Update submodules automatically on checkout | on | `updateSubmodulesOnCheckout` |
| Remember 'checkout' state in Create Branch dialog | on | `createBranchSheetCheckoutDontRemember` (inverted) |
| Show -+ marks (in diffs) | off | `diffShowChangeMarks` |
| Show * for tabs with uncommitted changes | on | `disableAutomaticStatusUpdate` (inverted) |
| Compact branch labels | on | `compactBranchLabels` |
| Disable syntax highlighting | off | `disableSyntaxHighlighting` |
| Source Code Folders | — | stored in `repositories.toml` |

## Commit
| Setting | Default | Key |
|---|---|---|
| Commit subject low / high limit | 50 / 70 | `commitSubjectLimitLow`, `commitSubjectLimitHigh` |
| Page guide at column | off, 70 | `pageGuideLinePosition` |
| Check spelling as you type | on | `enableCommitSpellChecking` |

## Git
| Setting | Notes | Key |
|---|---|---|
| Git Instance | Fork's bundled git (2.50.1), Xcode/system git, Homebrew git, or a custom binary | `gitInstanceType`, `customGitInstancePath` |
| ENV PATH | *Parent process + brew* (default), *Parent process*, *System shell* | `envPathMode` |
| Enable verbose Git output | Adds `GIT_TRACE`, `GIT_TRACE_CURL`, `GIT_SSH_COMMAND="ssh -vvv"`, `GIT_TRACE_PACKFILE`, `GIT_TRACE_PERFORMANCE` | `verboseGitOutput` |
| Global User Information | Name / email in your global git config | — |

A custom git binary must have the standard layout: Fork sets `GIT_EXEC_PATH` to `<binary folder>/../libexec/git-core`.

## Integration
| Setting | Choices | Key |
|---|---|---|
| Terminal Client | Terminal, iTerm2, Hyper, Kitty, Warp, Ghostty | `terminalClient` |
| Merge Tool | FileMerge, Beyond Compare, Kaleidoscope 2/3/4, KDiff3, P4Merge, Araxis Merge, DiffMerge, VS Code, UnityYAMLMerge, Custom (path + arguments) | `mergeTool`, `externalMergeToolCustom*` |
| External Diff Tool | as above, plus BBEdit | `externalDiffTool`, `externalDiffToolCustom*` |
| Default GitHub / Bitbucket Tool | Fork or another app; sets the system handler for website "open" links | (macOS setting) |
| Highlight bugtracker links | on | `showBugtrackerHyperlinks` |
| Use GitHub as avatar service | on (off = no external avatar service) | `disableExternalAvatarService` (inverted) |
| Command Line | Install / Uninstall the `fork` tool | — |
| AI Agent Integration | Edit the commit-message and code-review prompts | `aiCommitMessageRequest`, `aiCodeReviewRequest` |

## Custom Commands
Global [custom commands](Custom-Commands).

## Updates
Automatically check (on) / download (off), interval *Hourly / Daily / Weekly*, channel *Stable (delayed 1 week)* or *Develop*. Keys: `SUEnableAutomaticChecks`, `SUAutomaticallyUpdate`, `SUScheduledCheckInterval`, `applicationUpdateChannel`.

## Settings with no UI
Change these with Fork quit, e.g. `defaults write com.DanPristupov.Fork maxCommitCount -int 300000`.
| Key | Default | Effect |
|---|---|---|
| `maxCommitCount` | 100000 | Maximum commits loaded in the commit list |
| `contextSize` | 3 | Default diff context lines |
| `automaticStatusUpdateInterval` | 60 | Seconds between background status refreshes |

Dialogs remember their last options in defaults, e.g. `pushSheetPushAllTags`, `pullSheetRebase`, `fetchSheetFetchAllRemotes`, `deleteStashAfterApply`, `cherryPickSheetAppendOriginSha`.
