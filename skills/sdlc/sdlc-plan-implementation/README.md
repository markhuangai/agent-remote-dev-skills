# Deliver an approved plan

Use `sdlc-plan-implementation` when you have a specific plan and want a
tested GitHub PR ready for human review. You can supply a plan directly or
continue from `sdlc-plan`.

## Install the delivery skills

The Codex plugin already includes the four delivery skills. With the plugin,
use `$markhuangai-skills:sdlc-plan-implementation` in the example below.

For delivery alone in one Codex project, install these four skills together.
This Bash command uses Node.js 22.20+ and an authenticated GitHub CLI to
select the latest stable release. Back up custom copies before installing.

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" --agent codex --copy --yes \
    --skill sdlc-plan-implementation plan-audit sdlc-verify pr-review-loop
```

You also need Git, an authenticated GitHub CLI, Python 3.12+, the project's
test tools and permission to publish a branch and PR. Your agent must be
able to start independent read-only sessions without conversation history.

## Start delivery

Identify the plan in chat, a file or an issue. Include the original request
and any scope decisions so the verifier can catch omissions in the plan.
If the plan is the entire request, say so.

```text
$sdlc-plan-implementation Use the CSV import request above and revision 2 of plans/import.md.
I approve that revision for delivery on a new branch, including edits, tests, commits,
pushes, PR creation, in-scope review fixes, replies and thread resolutions.
Stop for human review.
```

The agent stays read-only until you approve the exact revision and actions.
It can then make a first correction within scope. If that fix fails to solve
the problem or causes another regression, the agent pauses and asks you to
choose how to proceed. Unrelated fixes need your explicit approval.

## What happens next

```mermaid
flowchart TD
    A[Check approval, repository and tools] --> B[Implement or fix]
    B --> C[Check the change against the plan and the original request]
    C -->|Blocker| H{Authorized first correction?}
    C -->|Both pass| D[Run local tests and agreed pre-PR QA]
    D -->|Blocker| H
    D -->|Pass| E[Open or update the PR]
    E --> F[Verify CI, PR-stage QA and feedback on this commit]
    F -->|Blocker| H
    F -->|Pass| G[Hand off for human review]
    H -->|Yes| B
    H -->|No| I[Pause and ask you]
    I -->|You authorize a remedy| B
```

`plan-audit` checks the exact plan. A separate `sdlc-verify` reviewer
checks the original request, regressions and quality. Every fix needs both
reviews and the applicable tests again before pushing.

For a hands-on QA task, a fresh agent might try the import in a sandbox.
The coordinator checks the saved prices independently and repeats a failed
task on the corrected build. The [review guide](references/review-fixes.md)
explains which findings require changes.

`pr-review-loop` checks the latest commit. You get the PR link, commit,
review results, test evidence and any outstanding approvals or blockers.
Merging and deployment need separate permission.

[Agent instructions](SKILL.md)
