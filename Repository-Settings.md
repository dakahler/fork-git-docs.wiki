# Repository Settings

**Repository ▸ Settings for This Repository…**, or the repository header's ⋯ menu. These settings apply to one repository.

| Tab | Settings |
|---|---|
| **General** | User name and email for this repository (or *Use global git credentials*). *Use global Git configuration file* (choose an alternative file). **Lean Branching ▸ Main Branch**. Diff **Tab Width**. *No fast-forward on merge*. |
| **Commit** | *Add Signed-off-by line*, **Commit template** (sets `commit.template`) |
| **Issue Tracker** | [Issue tracker link](Issue-Tracker-Links) rules, Local or Shared |
| **GPG** | Signing key, or *GPG Disabled* |
| **Custom Commands** | [Custom commands](Custom-Commands) for this repository, Local or Shared |

Fork-specific values are saved in `.git/fork/config.toml`. Identity, templates and similar go to the repository's git config. See [Files and Configuration](Files-and-Configuration).

The repository header menu also has **Rename Repository** (display name only) and **Copy Repository Path**.
