# Plan a change

Start with an idea, a question or a ticket. The planner checks the target
repository, compares approaches and asks you to settle open choices before
drafting the affected work.

## Try it

Invoke the skill explicitly. Use `$sdlc-plan` in Codex, `/sdlc-plan` in
Claude Code or `@sdlc-plan` in OpenCode v2.

```text
$sdlc-plan Let store managers import products from CSV. Existing prices must survive a failed import.
$sdlc-plan Plan a proof of concept to find out whether our parser fits the worker's memory limit.
$sdlc-plan Plan https://github.com/OWNER/REPO/issues/123 for a PR targeting release/2.x.
```

For the CSV import, the plan might ask a fresh agent to import a file with
one invalid row in a sandbox. A separate check would reopen the store and
compare saved prices with their original values. Planning describes the
check. Execution waits for delivery approval.

## What you get

- A plan with scope, exclusions, dependencies, risks, tests and acceptance
  criteria. A proof of concept also identifies what result would justify
  continuing.
- One ticket per independently useful change, with its tests and QA. For
  multiple PRs, the plan shows which changes must land first.
- A review by specialists and a fresh critic. A plan stays provisional until
  all open choices are settled and every reviewer agrees to the same revision.

Keep the plan in chat or approve saving it as Markdown or GitHub issues.
To start implementation, approve the exact revision and delivery actions
separately. Publishing a plan alone leaves the code untouched.

[Agent instructions](SKILL.md)
