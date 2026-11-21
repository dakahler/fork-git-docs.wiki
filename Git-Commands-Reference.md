# Git Commands Reference

What Fork runs for common actions, as observed in Fork 2.71. `[…]` = depends on the options chosen. After commands that move HEAD, Fork also runs `git submodule update --init --recursive` when *Update submodules automatically on checkout* is on.

## Working copy and commits
| Action | git |
|---|---|
| Stage / unstage files | `add --force --pathspec-from-file=-` / `reset -q --no-refresh HEAD --pathspec-from-file=-` |
| Stage all | `add -A` |
| Discard changes | `checkout-index --index --force -z --stdin` |
| Commit | `commit [--amend] [--signoff] [--gpg-sign=<key>] [--no-verify] --file=<message file>` |
| Status refresh | `status --no-optional-locks --porcelain -z --untracked-files=all` |

## Branches and tags
| Action | git |
|---|---|
| New branch (and check out) | `checkout --no-track -b <name> <start>` |
| Check out | `checkout <branch>`; if local changes block it: `stash save -m "Autostash…"`, `checkout`, `stash pop --index` |
| Check out remote branch | `checkout --track -b <name> <remote>/<name>` |
| Rename / delete | `branch -m <old> <new>` / `branch --delete --force <name>` |
| Fast-forward (not checked out) | `update-ref refs/heads/<b> refs/remotes/<r>/<b>` |
| Set / remove upstream | `branch --set-upstream-to` / `branch --unset-upstream` |
| New tag | `tag <name> <ref> [--annotate -m <msg>] [--sign --local-user=<key>]`, then `push <remote> refs/tags/<name>` if *Push* is ticked |
| Delete tag | `tag --delete <name>` [+ `push <remote> --delete refs/tags/<name>`] |

## Remotes
| Action | git |
|---|---|
| Fetch | `fetch --prune [<remote> \| --all] [--tags] --progress` |
| Pull | `pull --rebase=<true\|false> <remote> [<branch>] --prune --progress` |
| Push | `-c push.default=upstream push <remote> refs/heads/<b> [--tags] [--set-upstream] [--force-with-lease] --verbose --progress` |
| Delete remote branch | `push <remote> --delete refs/heads/<b>` |
| Add / rename / remove remote | `remote add` / `remote rename` / `remote remove` |
| Disable automatic fetch | `config remote.<r>.disableimplicitfetch true` |
| Clone | `clone --recurse-submodules <url> <dir> --verbose --progress` |

## Merge, rebase, history
| Action | git |
|---|---|
| Conflict prediction | `merge-tree --write-tree …` (merge, cherry-pick, revert), `replay --onto …` (rebase) |
| Merge | `merge [--no-ff \| --squash \| --no-commit] <branch>` |
| Rebase | `rebase <onto> [--update-refs]` |
| Interactive rebase | `-c sequence.editor=fork_ri -c core.editor=fork_ri rebase -i --autosquash [--update-refs] <base>` |
| Cherry-pick | `cherry-pick [--no-commit] [-x] [-m <parent>] <sha>` |
| Revert | `revert [--no-edit] [--no-commit] [-m <parent>] <sha>` |
| Abort | `cherry-pick --abort` (likewise for merge, rebase and revert) |
| Reset | `reset --soft\|--mixed\|--hard <sha>` |
| Bisect | `bisect start` / `bisect good\|bad` / `bisect reset` |
| Blame | `blame --porcelain` |

## Stashes
| Action | git |
|---|---|
| Save stash | `stash save -m <msg>` (with *Stage new files*: `add` first) |
| Stash selected files | `stash push -m <msg> -- <files>` |
| Save snapshot | `stash create <msg>` + `stash store --message <msg> <sha>` |
| Apply / apply and delete | `stash apply --index` / `stash pop --index` |
| Rename | `commit-tree` + `stash store` + `stash drop` |
| Delete | `stash drop` |

## Worktrees, submodules, LFS, Git Flow
| Action | git |
|---|---|
| New worktree | `worktree add -b <branch> <path> <start>` |
| Delete worktree | `worktree remove --force <path>` |
| Add / delete submodule | `submodule add --force --progress <url> <path>` / `submodule deinit --force <path>` + `rm -r <path>` |
| LFS | `lfs track <pattern>`, `lfs ls-files`, `lfs locks`, `lfs fetch <remote>`, `lfs pull <remote>`, `lfs prune --verbose`, `lfs lock`/`unlock [--force]` |
| Git Flow init | writes `gitflow.*` config, `branch --no-track develop`, `flow init -d` |
| Git Flow start / finish | `flow feature start <name> <base>` / `flow feature finish <name> [-r] [-k]` (release and hotfix alike) |
| Git Flow deinit | `config --remove-section gitflow.{path,prefix,branch}` |
| Lean Branching | start `checkout --no-track -b <name> <main>`, sync `rebase <main> --rebase-merges`, finish `checkout <main>` + `merge <name>` |
