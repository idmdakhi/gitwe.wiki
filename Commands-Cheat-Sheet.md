# Commands Cheat Sheet

| Command | Description |
| :--- | :--- |
| `gitwe init` | Create a `.gitwe/gitwe.yaml` workflow definition. |
| `gitwe start <type> <name> [base]` | Create and switch to a new topic branch. |
| `gitwe finish <type> <name>` | Merge the topic branch into its target. |
| `gitwe finish --continue` | Resume after resolving conflicts. |
| `gitwe finish --abort` | Abort the current finish operation. |
| `gitwe update <type> <name>` | Rebase/merge the base into the topic. |
| `gitwe publish <type> <name>` | Push the branch and set upstream. |
| `gitwe delete <type> <name>` | Delete the branch (locally and optionally remotely). |
| `gitwe list` | Show all branches of a given type. |
| `gitwe overview` | Show the current repository state. |
| `gitwe doctor` | Diagnose and optionally fix workflow issues. |
| `gitwe config list` | Show the effective configuration. |
| `gitwe config validate` | Validate the workflow file. |
| `gitwe version` | Print the version (`--json` for machine-readable). |

**Global Flags:**
- `-v, --verbose` – Show Git commands.
- `--config <path>` – Use a custom config file.
- `--format json|yaml|table` – Change output format.
