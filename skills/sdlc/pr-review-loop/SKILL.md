---
name: pr-review-loop
description: Monitor a GitHub PR, independently assess each batch of findings, fix necessary in-scope defects and ask about optional changes. Verify tests and configured reviews on each head through handoff for human review.
license: Apache-2.0
---

# PR Review Loop

Verify CI and reviews on the latest PR commit until `automation_clean` or a
documented blocker. A direct request to run this workflow authorizes necessary
in-scope fixes, tests, commits, normal pushes, replies and thread resolutions.
Carry a delivery workflow's existing user authorization without asking again.
Honor narrower restrictions. Discussion of the skill grants no mutation authority.

Never merge, deploy, force-push, rewrite published history, change repository
settings, approve another author's CI, trigger an external reviewer, or create
follow-up issues without separate direct user authorization. Use follow-up
commits and preserve unrelated work. Do not change Git identity or credentials.

## Resolve the PR and validation policy

Verify GitHub authentication, repository, open/non-draft PR, author, base, head
branch/SHA, local branch, worktree baseline, and the applicable instructions.
Before editing, require the local branch to match the remote PR head. Stop on
divergence; never reset or auto-stash other work.

Resolve exact required check names and automated-reviewer identities from the
repository's instructions, workflows, applicable branch protection, and rulesets.
Inspect the live PR for checks or automated reviewers that register after opening.
Do not require Codex, CodeRabbit, CodeQL, or another service solely because this
skill supports it. Do not claim no reviewer is configured merely because none
has appeared yet. If configuration cannot be verified, report that evidence gap.

For plan delivery, locate `sdlc-verify` and retain the original brief, exact
plan, scope decisions, repository findings, initial diff comparison, fix
history, both reviews and test assignments.
For a standalone PR, use the requested scope, repository rules and the change
at first inspection as the comparison point. Recover earlier fixes from the
PR history. Both paths require independent assessment. Track failed outcomes,
causes and attempted fixes across pushes and resumptions.
Block missing required checks. Use GitHub reviewer logins or the supported
`codex` and `coderabbit` aliases. For other services require a submitted review
on this head or a separately verified repository completion signal.

Default to full validation. Read [validation modes](references/validation-modes.md)
before waiting when the repository has advisory review workflows, no remote
checks or a review-first policy. An empty check list alone cannot establish
that CI is absent. After `reviews_clean`, the authorized caller still needs
to complete full validation.

## Wait and collect

Run the packaged helpers from the target checkout. Resolve `<skill-directory>`
to this installed skill's actual directory, not a hardcoded user path.

```bash
python3 "<skill-directory>/scripts/wait_for_pr_state.py" \
  --repo OWNER/REPO --pr PR_NUMBER \
  --require-check REQUIRED_CHECK \
  --require-reviewer CONFIGURED_REVIEWER \
  --poll-seconds 120 --quiet-seconds 180 --max-wait-seconds 5400
```

Repeat requirement flags for every required gate. Omit flags for requirements
that do not apply. Remote checks must be stable and terminal, and required
reviews must belong to the current head/cycle. Default to 90 minutes
per head, retaining the remaining budget across helper calls for that same head.
Launch long waits in the host's background/yield mechanism and keep progress
updates responsive. Stop immediately on a user stop or closed/merged PR.

Interpret the receipt literally. `terminal` permits collection and diagnosis;
it does not mean checks passed or findings were handled. Missing required results,
skipped required checks, unavailable required reviewers, and stale reviews cannot
certify completion. A reviewer quota/rate-limit notice is not a completed review.
Report any required-reviewer unavailability as a blocker, unless the user or
repository explicitly defines an acceptable alternative and it is verified.

### Collect the current reviews

After the terminal gate, collect every review surface with pagination:

```bash
python3 "<skill-directory>/scripts/fetch_pr_review_state.py" \
  --repo OWNER/REPO --pr PR_NUMBER --reviewer CONFIGURED_REVIEWER
```

Repeat `--reviewer` for custom required logins; known Codex/CodeRabbit indicators
are always summarized. Collect conversation comments, submitted review bodies,
inline threads and replies, reactions, resolved/outdated state, and all historical
findings. Record each actionable surface with its stable IDs, author, reviewed
SHA, current cycle, canonical finding, evidence, disposition, test and fix SHA.
Deduplicate claims without dropping their individual discussion surfaces.

While checks/reviewers are active, read-only provisional investigation is allowed.
Do not edit, reply, resolve, commit, push, or retry a job before the terminal fence.
Immediately before each mutation refetch the head, checks, and reviewer state;
if any gating check or supported reviewer is active or the head changed, return
to waiting and collection.

## Assess each batch independently

Before acting on any batch, including a single finding, follow the
[assessment procedure](references/assess-findings.md). Use one fresh
read-only assessor independent of the implementer and source reviewers.
Consult a specialist only for a specific open question. Supply the exact
revision, scope, complete batch, evidence, user decisions and fix history.
Wait for evidence and a recommendation for every finding before editing
code or tests, replying or resolving. Stop on missing or stale assessment.

- **Automatic** — proceed only with a confirmed, necessary, authorized
  first correction within scope. Choose the smallest safe change. A severity
  label or failed check alone cannot establish permission.
- **User decision** — group all other choices, including advisory, unrelated
  and disproved claims. Give evidence, consequences and a recommendation
  per finding. For new scope, repeated failures or causes, or a regression
  from a previous fix, show cumulative growth and the smallest safe option.
  Wait before another edit or review covering that issue, even on a new head.
  Never interpret silence as a decision.
- **Declined** — explain each decision on the PR without asking again.
  Reply and resolve on the applicable threads. For a finding with no thread,
  link its source in a PR conversation comment. Verify each action.
  Reuse recorded decisions across heads unless the evidence or scope changes.
  Do not change code, open a ticket or restart reviews for a declined item.
- **Blocked** — keep unresolved material risks and disputes open. A required
  check still blocks handoff even when the underlying issue is unrelated.

Follow [reviewer signals and thread actions](references/reviewer-signals.md)
for all supported services, including verified fixes. Honor read-only limits.
Never resolve another person's unrelated discussion, dismiss their review
or represent a deferred issue as fixed.

## Diagnose CI and publish fixes

Inspect every failed gating check and its exact run/job logs and head SHA, including
child jobs behind a successful matrix parent. Separate code/test failures from
verified transient infrastructure, external unavailability, and ambiguous errors.
Never infer a transient cause from passing local tests.

One retry of a verified transient Actions failure per head/check is permitted
under the workflow request, after confirming the same head and no newer attempt.
Prefer the exact failed job. Never retry deterministic or ambiguous failures,
an external reviewer, or an ambiguous mutation response. Refetch state before
retrying any uncertain operation; repeated failure is a blocker.

1. Batch automatic fixes and those the user selected. Reuse real checks
   and fixtures. Add only missing assertions for distinct failures or required
   cases. Combine equivalent inputs and preserve required checks.
2. For plan delivery, invoke `sdlc-verify` on the complete revision before
   each fix push. Require both `conformant` against the exact plan and
   `verified` against the original request and project rules. Any further
   source or test change invalidates both results. Assess new findings
   before further fixes.
3. Run assigned local checks and require passing results. Commit only intended
   paths. Confirm the committed content matches the reviewed and tested change,
   push normally and verify the remote head.
4. Recheck applicable requirements, CI and reviews on each new head. Reconcile
   fixed threads after verifying the pushed fix and new-head tests.

## Verify completion

Save the final terminal receipt, recollect complete review state and verify
every finding has a current assessment and a completed disposition. Pending
user choices block handoff. Immediately before handoff, revalidate the
receipt with the same requirement, phase and advisory workflow flags.

```bash
python3 "<skill-directory>/scripts/wait_for_pr_state.py" \
  --repo OWNER/REPO --pr PR_NUMBER \
  --require-check REQUIRED_CHECK --require-reviewer CONFIGURED_REVIEWER \
  --verify-receipt RECEIPT.json
```

Drift in the head, local evidence, gating checks or their native runs, reviewer
state, or activity reopens the gate. Report `automation_clean` only in the full
phase with no deferred work, outstanding required fix or unfinished disposition.
Require empty `required_check_problems` and `required_reviewer_problems`,
`required_reviewers_satisfied` true, and passing evidence for every assigned test.

- With remote validation, require a non-empty check set and `all_checks_nonblocking`
  true. Verify required checks passed, any optional skips were expected, and
  native Actions results agree with rollups.
- With no remote validation, require `local_tests_passed` true, the revalidated
  `local_test_fingerprint` and zero observed gating checks. Report
  the local results and explicitly state that no remote CI applied.

Require complete Codex/marked-review thread-action receipts when those services
appear. Preserve the documented CodeRabbit fixed-thread exception while still
requiring its configured current-head review. Non-blocking findings must have
evidence-backed dispositions and remain visible in the handoff.

Report PR URL/head, checks, review outcomes, remaining non-blocking findings,
fixes/tests/commits, dispositions, and GitHub merge/review state. Human approval
need not be complete: use `automation clean; awaiting human review` when that is
the remaining gate. Do not call conflicts, missing approvals, or ruleset blockers
merge-ready. A timeout or inaccessible required result is a blocked handoff with
the last head, pending identities, elapsed budget, evidence, and next action.
