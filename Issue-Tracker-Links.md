# Issue Tracker Links

Fork turns issue IDs in commit messages into links, e.g. `#123` → a GitHub issue, or `PROJ-45` → Jira.

**Set up:** [Repository Settings](Repository-Settings) ▸ **Issue Tracker**. Add a rule, or a sample (*GitHub*, *Jira*, *Jira Multiproject*). Each rule has a name, a regex, a URL (`$1`, `$2` = capture groups) and a live test against a sample message. Rules are **Local** (just you) or **Shared** (committed).

| Scope | File |
|---|---|
| Local | `.git/issuetracker` |
| Shared | `.issuetracker` in the repository root |

Both use git-config format (backslashes must be escaped):
```ini
[issuetracker "Jira"]
  regex = "PROJ-(\\d+)"
  url = "https://jira.example.com/browse/PROJ-$1"
```

Links are shown when **Preferences ▸ Integration ▸ Highlight bugtracker links in commit messages** is on.
