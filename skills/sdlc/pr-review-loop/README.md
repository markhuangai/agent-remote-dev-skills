# Get an open PR ready for human review

Use `pr-review-loop` on an open, non-draft GitHub PR. Start in the target
checkout on the PR branch with Git, an authenticated GitHub CLI, Python
3.12+ and the project's test tools.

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

The agent confirms which checks and reviewers the repository requires,
then evaluates feedback against the current change. If a reviewer proposes
replacing the CSV parser, the agent first checks which supported input
fails. If the cause is a missing price check, it fixes that check and keeps
the parser. Advisory findings stay visible without starting another fix cycle.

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
