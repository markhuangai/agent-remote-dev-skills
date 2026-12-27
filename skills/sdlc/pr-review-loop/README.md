# Get an open PR ready for human review

Use `pr-review-loop` on an open, non-draft GitHub PR. Start in the target
checkout on the PR branch with Git, an authenticated GitHub CLI, Python
3.12+ and the project's test tools. The agent needs independent read-only
sessions. You can use this skill on its own for an existing PR.

## Choose what the agent can do

To inspect feedback without changing anything, state the limit explicitly.

```text
$pr-review-loop Inspect PR #123 read-only. Report blockers and proposed fixes.
Do not edit, push, retry jobs, reply or resolve threads.
```

To authorize the full loop, ask the agent to run it.

```text
$pr-review-loop Run the review loop on PR #123 through handoff for human review.
```

The full loop can fix in-scope blockers, run tests, commit, push, reply and
resolve relevant threads. It can retry a confirmed transient Actions failure
once per check and commit. Merging and deploying require separate permission.

## What the loop checks

One independent assessor investigates each batch before the agent acts.
It can consult a specialist on a specific question. You get the evidence,
impact and a recommendation for each decision.

For example, a CSV importer saves an invalid price. One reviewer suggests
checking the price and another wants a new parser. The agent fixes the
confirmed validation defect automatically within scope and asks you about
the optional parser change. If you decline, it explains why in the thread
and resolves it without another prompt. It opens no follow-up issue on its own.

Every fix requires the assigned checks. When delivering an approved plan,
both `sdlc-verify` reviewers must also pass the revised code before each
push. See the [assessment guide](references/assess-findings.md).

If a fix fails to solve the problem or causes another regression, the agent
pauses and asks you how to proceed. A required check can block handoff even
when the failure predates the PR. Fixing an unrelated issue in this PR
requires your explicit approval, including for test changes.

After each push, the agent verifies the new commit. The default wait is up
to 90 minutes per commit, with two-minute checks and a three-minute stability
window. A timeout reports the missing result and next action.

The handoff includes the PR link, commit, checks, review outcomes, fixes and
remaining blockers. `automation_clean` can still mean a human approval is due.

See [validation modes](references/validation-modes.md) for repositories
without CI or with review-first workflows, and
[reviewer signals](references/reviewer-signals.md) for how the agent handles
feedback and replies.

[Agent instructions](SKILL.md)
