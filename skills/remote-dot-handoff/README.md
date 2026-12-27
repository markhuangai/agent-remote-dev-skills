# Hand a plan to Dot

Use `remote-dot-handoff` to take a plan from a file or conversation into a
new Dot session. The exporter writes one Markdown file. It leaves the source
alone and never contacts Dot.

```text
$remote-dot-handoff Export the CSV import plan we just discussed. Dot should finish planning only.
$remote-dot-handoff Export plans/import.md to import-handoff.md with the existing approval limits.
```

Copy the entire file into Dot. The default filename is `dot-handoff.md`.
The file includes the source revision, target repository and base, open
questions, approval limits and checks to run.

## Who applies the changes?

| Mode | When to use it | Who writes code |
| --- | --- | --- |
| v2 (default) | Start here, even if the plan has no patches yet. | Root Dot applies reviewed patches in an isolated worktree. Subagents have read-only access. |
| v1 | Keep an approved v1 handoff, or explicitly choose v1 for a finished plan after verifying worker write access. | Native workers implement and test in separate worktrees. Root Dot coordinates. |

A **not patch-ready** label means decisions, patches or reviews are still
missing. Even a complete patch needs a check against the target base and
approval for delivery. Existing approvals keep their original owner and limits.

Both modes use native Dot agents within your spending limits. Dot usage may
count against your quota. See the [model selection rules](SKILL.md#opening)
and [checks before delivery](SKILL.md#checks-and-delivery-in-both-modes).
