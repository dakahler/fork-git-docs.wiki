# Custom Commands

Add your own commands to Fork's context menus and to Quick Launch. A command either runs an **action** straight away or first shows a small **dialog** (UI).

## Where they live
| Scope | Edit in | File |
|---|---|---|
| Global | Preferences ▸ Custom Commands | `~/Library/Application Support/com.DanPristupov.Fork/custom-commands.json` |
| Repository (local) | Repository Settings ▸ Custom Commands, *Local* | `.git/fork/custom-commands.json` |
| Repository (shared) | Repository Settings ▸ Custom Commands, *Shared* | `.fork/custom-commands.json` (commit it to share it) |

Shared commands come from the repository, so Fork asks you to **Trust this repository** before running them. Use the **+** menu to add a Commit, File, Repository, Branch or Submodule command.

## File format
A JSON array. The first element is the format version.
```json
[
  { "version": 2 },
  {
    "name": "Show branch",
    "target": "reference",
    "referenceTargets": ["localBranch", "remoteBranch"],
    "action": { "type": "sh", "script": "git show ${ref}", "showOutput": true, "waitForExit": true }
  }
]
```

| Key | Values |
|---|---|
| `target` | `repository`, `revision` (commit), `file`, `reference`, `submodule` |
| `referenceTargets` | `localBranch`, `remoteBranch`, `tag` (for `reference`) |
| `os` | `macOS`, `windows` (omit for both) |
| `action.type` | `sh` (bash `script`), `process` (`path` + `args`), `url` (`url`), `cancel` |
| `action` options | `showOutput`, `waitForExit` |

## Dialogs (`ui`)
```json
"ui": {
  "title": "New branch", "description": "Create a branch from the selection",
  "controls": [
    { "type": "textBox", "textBoxType": "generic", "title": "Name", "placeholder": "feature/…" },
    { "type": "checkBox", "title": "Force", "checkedValue": "--force", "uncheckedValue": "" },
    { "type": "dropdown", "dropdownType": "references", "filter": "refs/heads refs/tags" },
    { "type": "textBox", "textBoxType": "filepath", "dialogType": "openFile", "defaultDirectory": "~" }
  ],
  "buttons": [
    { "title": "Create", "action": { "type": "sh", "script": "git branch ${text} ${ref}" } },
    { "title": "Cancel", "action": { "type": "cancel" } }
  ]
}
```
- `dialogType` is `openFile`, `openDirectory` or `saveFile`. Text boxes also accept `text` (a default value).
- Dropdown `filter` takes ref prefixes separated by spaces, e.g. `refs/heads/feature refs/remotes/origin`.

## Variables
| Variable | Value |
|---|---|
| `${repo:path}`, `${repo:name}` | Repository path / name |
| `${sha}`, `${sha:abbr}` | Selected commit |
| `${ref}`, `${ref:short}`, `${ref:full}` | Selected branch or tag (name, without remote prefix, full ref) |
| `${file}`, `${file:name}` | Selected file (path, file name) |
| `${submodule}` | Selected submodule |
| `${git}`, `${sh}` | Fork's git binary, `/bin/sh` |
| `${text}`, `${path}`, `${path:name}`, `${value}` | Values from dialog controls |

Older `$`-style names (`$path`, `$SHA`, `$filepath`, …) still work.
