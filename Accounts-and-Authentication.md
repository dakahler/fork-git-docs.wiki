# Accounts and Authentication

## Hosting accounts
**Fork ▸ Accounts…** connects:

| Service | Sign-in |
|---|---|
| GitHub | OAuth (browser) or Personal Access Token |
| GitHub Enterprise Server | Token |
| GitLab / GitLab self-managed | Personal Access Token |
| Bitbucket | OAuth or API token |
| Bitbucket Server | Token |
| Gitea | Token |
| Azure DevOps | Token |

With an account connected, Fork can:
- browse your repositories and starred repositories when cloning
- authenticate HTTPS remotes
- show avatars
- create pull requests
- show notifications in the menu bar (optional, per account)

Accounts aren't used for HTTPS when Fork is set to use a custom git binary.

## HTTPS and SSH credentials
- Passwords and SSH key passphrases are requested when needed. Tick **Remember in Keychain** to store them.
- Fork also confirms unknown SSH host keys.
- Per repository, untick **Use global git credentials** in [Repository Settings](Repository-Settings) to use separate credentials.

## SSH keys
**Fork ▸ Configure SSH Keys…**: **New SSH Key…** generates a key, and **Open Existing SSH Key…** adds one you already have. Note: you can't use several SSH keys on the same server.

## GPG signing
[Repository Settings](Repository-Settings) ▸ **GPG**: pick a key to sign commits and tags. If GPG isn't installed, Fork shows how to set it up:
```sh
brew install gnupg pinentry-mac
echo "pinentry-program $(which pinentry-mac)" >> ~/.gnupg/gpg-agent.conf
killall gpg-agent
```
Fork looks for `gpg` in `/opt/homebrew/bin`, `/opt/local/bin` and `/usr/local/bin`.

## Opening Fork from websites
**Preferences ▸ Integration ▸ Default GitHub Tool / Default Bitbucket Tool** can make Fork the app that opens GitHub's "Open with GitHub Desktop" and Bitbucket's "Clone in Sourcetree" buttons. See [Command Line and URLs](Command-Line-and-URLs).
