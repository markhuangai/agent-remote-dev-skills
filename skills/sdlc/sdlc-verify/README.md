# Check a change against the plan and the original request

Use `sdlc-verify` before opening a PR or pushing a fix. It includes the plan
conformance check previously offered separately as `plan-audit`.

```text
$sdlc-verify Check the current checkout from <base SHA> against revision 2 of
plans/import.md and my original CSV import request above. Existing prices
must survive a failed import.
```

Supply the exact plan, planned tests, original request, clarifications,
exclusions and base commit. If the plan is the entire request, say so.
Two independent read-only reviewers inspect the same checkout, including
uncommitted changes. The caller runs the tests.

| Reviewer | What it checks in this example | Passing verdict |
| --- | --- | --- |
| Plan | Does the importer report the invalid row and do the planned tests cover it? | `conformant` |
| Request and quality | Could the importer save earlier rows before failing, even if the plan omitted that case? | `verified` |

You get both verdicts with evidence. A plan gap returns `nonconformant` and
a required product correction returns `changes_required`. Either role can
return `blocked` when it lacks evidence or a decision. Both must pass for
the same revision. A code or test change requires both reviews again.

If you use a custom plan auditor, select it explicitly for the first role.
The request reviewer remains independent.

[Agent instructions](SKILL.md)
