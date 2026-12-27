# Check a change against its plan

Use `plan-audit` to answer “Did we implement everything we agreed to?”
For example, the CSV import plan might require reporting the row number
of a malformed price. An error message that omits the row number misses
that requirement even if the import correctly stops.

```text
$plan-audit Check the current checkout against revision 2 of plans/import.md,
including its planned tests. Use <base SHA> as the starting commit.
```

Replace `<base SHA>` with the exact commit available locally. You can also
identify the plan in chat. The auditor needs Git and a fresh read-only
session that can inspect the full change, including uncommitted files.

The result covers each criterion and cites the implementation or test
evidence. A reviewer can credit an existing test that already checks the
required behavior. Test execution is a separate step.

| Verdict | Meaning |
| --- | --- |
| `conformant` | The change covers every plan criterion. |
| `nonconformant` | The change misses or contradicts a requirement, lacks a planned check or exceeds the agreed scope. |
| `blocked` | The reviewer lacks a clear plan, base, evidence or independent session. |

Use `sdlc-verify` separately to catch things the plan itself missed.

[Agent instructions](SKILL.md)
