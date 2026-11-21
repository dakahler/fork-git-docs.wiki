# Files and Configuration

## Per user
| Location | Contents |
|---|---|
| `defaults` domain `com.DanPristupov.Fork` | Preferences and remembered dialog options ([Preferences](Preferences)) |
| `~/Library/Application Support/com.DanPristupov.Fork/repositories.toml` | Source folders (`source_dirs`, `scan_depth`, `ignore`) and known repositories (`[[repository]] path`, `opened`) |
| `…/session.json` | Open windows, tabs and workspaces |
| `…/accounts.json` | Connected hosting accounts (tokens are in the Keychain) |
| `…/custom-commands.json` | Global [custom commands](Custom-Commands) |
| Keychain | HTTPS passwords, SSH passphrases, account tokens |

## Per repository (inside `.git/`)
| File | Contents |
|---|---|
| `.git/fork/config.toml` | `pinned_references`, `sign_off`, `tab_width`, `show_bugtracker_links`, `trust_shared_commands`, `lean_branching_main_branch`, `lean_branching_no_fast_forward`, `recent_new_branch_prefix`, `gitignore_suggestion_dismissed`, `recent_revision_search_queries` |
| `.git/fork/worktree-config.toml` | Per-worktree view state: `draft_message`, `hide_stashes`, `hide_tags`, `hide_untracked_files`, `filter_references`, `hidden_references`, `collapse_all_mode`, `collapse_toggled_shas`, `expanded_sidebar_items` |
| `.git/fork/custom-commands.json` | Local custom commands |
| `.git/fork/sync` | Lean Branching sync state (during a sync) |
| `.git/issuetracker` | Local issue tracker rules |

## Shared (committed with the repository)
| File | Contents |
|---|---|
| `.fork/custom-commands.json` | Shared custom commands (run only after you trust the repository) |
| `.issuetracker` | Shared issue tracker rules |

## Git config keys Fork writes
| Key | Set by |
|---|---|
| `remote.<name>.disableimplicitfetch = true` | Unticking *Fetch <remote> automatically* |
| `gitflow.branch.*`, `gitflow.prefix.*`, `gitflow.path.hooks` | Git Flow ▸ Initialize (removed by Deinitialize) |
| `commit.template` | Repository Settings ▸ Commit |
| `user.name`, `user.email` | Repository Settings / Preferences identity fields |

## How Fork runs git
- Fork uses its bundled **git 2.50.1** by default, with **git-lfs** and **git-flow (AVH)**. Choose another git in [Preferences ▸ Git](Preferences#git).
- Commands run with `GIT_EDITOR=true`. Fork's git-lfs and git-flow folders are added to `PATH`. ENV PATH mode decides the rest.
- Interactive rebase uses Fork's helper `Fork.app/Contents/Resources/fork_ri` as the sequence and commit editor.
- Password and SSH prompts go through `fork_askpasswd`. GPG goes through a wrapper script that calls `gpg --batch --no-tty`.
- If `.git/index.lock` blocks an operation, Fork retries and offers **Remove .git/index.lock**.
