# Check a change against the original request

Use `sdlc-verify` to catch missing outcomes and regressions, even when the
implementation follows the plan exactly.

```text
$sdlc-verify Review the change from <base SHA> through the current checkout.
Use my original CSV import request above, including the requirement to preserve
existing prices when an import fails.
```

Supply the original request, clarifications, exclusions and exact base commit.
A fresh read-only reviewer traces the behavior through the code and tests.
The reviewer needs access to the full checkout and leaves test execution
to the caller.

For example, a plan might specify how to report an invalid price but omit
what happens to earlier rows. If the importer saves those rows before it
stops, a failed import can still change prices. The reviewer should show
where that happens and whether an existing test would catch it.

| Verdict | Meaning |
| --- | --- |
| `verified` | The requested outcomes are covered. Advisory findings can remain. |
| `changes_required` | The reviewer found a missing requirement or material defect with an in-scope fix. |
| `blocked` | A decision, independent review or evidence for a credible material risk is missing. |

Use `plan-audit` for a separate check against the exact plan.

[Agent instructions](SKILL.md)
