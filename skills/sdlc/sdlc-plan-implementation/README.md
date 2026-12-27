# Deliver an approved plan

Use `sdlc-plan-implementation` when you have a specific plan and want a
tested GitHub PR ready for human review. You can supply a plan directly or
continue from `sdlc-plan`.

## Install the delivery skills

The Codex plugin already includes the delivery skills. With the plugin,
use `$markhuangai-skills:sdlc-plan-implementation` in the example below.

For delivery alone in one Codex project, install the three skills together.
This Bash command uses Node.js 22.20+ and an authenticated GitHub CLI to
select the latest stable release. It includes the separate auditor only for
the older releases that require it. Back up custom copies before installing.

```bash
delivery=(sdlc-plan-implementation sdlc-verify pr-review-loop)
if tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name); then
  case "$tag" in v1.0.0|v1.0.1) delivery+=(plan-audit) ;; esac
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" --agent codex --copy --yes \
    --skill "${delivery[@]}"
fi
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
One independent assessor investigates each batch of findings before edits.
Necessary first corrections within scope proceed automatically. You receive
the other choices together with evidence and recommendations. Repeated
failures and regressions caused by an earlier fix come back to you.

## What happens next

```mermaid
flowchart TD
    A[Check approval, repository and tools] --> B[Implement or fix]
    B --> C[Two independent reviews in sdlc-verify]
    C -->|Findings| H[Independent assessment]
    C -->|Both pass| D[Run local tests and agreed pre-PR QA]
    D -->|Findings| H
    D -->|Pass| E[Open or update the PR]
    E --> F[Verify CI, PR-stage QA and feedback on this commit]
    F -->|Findings| H
    F -->|Pass| G[Hand off for human review]
    H -->|Necessary and authorized first fix| B
    H -->|Other choices| I[Ask you]
    I -->|Fix| B
    I -->|Skip| J[Explain and resolve applicable PR threads]
    J --> K[Continue only when required checks pass]
```

One reviewer checks the plan and planned tests. The other checks the
original request, regressions and project standards. Every fix needs both
reviews and applicable tests again before pushing. Declining a suggestion
leaves the code alone. A required check must still pass.

`pr-review-loop` checks the latest commit. You get the PR link, commit,
review results, test evidence and any outstanding approvals or blockers.
Merging and deployment need separate permission.

[Agent instructions](SKILL.md)
