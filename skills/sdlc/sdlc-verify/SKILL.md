---
name: sdlc-verify
description: Verify an implementation with two independent read-only reviewers. Check the exact plan and planned tests separately from the original request, regressions and project standards. Use before publishing a PR or fix, or for standalone verification.
license: Apache-2.0
---

# SDLC Verify

Verify the same revision against two independent sources. The caller runs
tests, handles findings and owns any edits. Verification grants no permission
to change code, publish, reply or resolve threads.

## Prepare both reviews

Recover the exact plan and planned tests separately from the original brief
and user decisions. Accept a file, issue, inline text or an identified
conversation revision. A standalone user request can specify its own plan
and acceptance checks. Use the same text for both only when the user
explicitly defined it as the entire request and plan. Never reconstruct a
missing source from the other. Ask only for missing inputs.

For each round launch **two different read-only subagents** in the active
CLI with conversation inheritance disabled. Let the host choose models and
effort. Start fresh sessions, separate from the planner, implementer and
findings assessor. Never give either reviewer the other's findings, earlier
verdicts, proposed fixes or the implementer's summary.

Honor an explicitly selected external auditor with equivalent isolation for
its assigned role. Follow its launcher and re-audit rules. Only a custom
plan auditor that requires resumption may reuse its own session for the
same plan and base. Never silently switch tools or reuse the request reviewer.

Give each reviewer only its role below, the shared restrictions and the same
repository root, exact locally resolved base SHA, branch, HEAD, pre-existing
work to exclude and validation assignments. Keep the checkout stable. Both
inspect the full change including staged, unstaged and relevant untracked
files. A clean copy missing the edits cannot establish coverage.

Require direct evidence for each criterion, including file and line, observed
behavior, consequence and minimum correction for any gap. Credit existing
tests that exercise the real path. Inspect assertions separately from test
execution and later CI. Neither reviewer may delegate, run tests, edit files
or mutate Git or external state.

## Reviewer 1 — Plan conformance

Supply the exact plan verbatim, including acceptance criteria, exclusions,
approved paths and planned tests. Check every obligation. Report only these
evidenced gaps.

- `missing_behavior` — a required outcome has no complete implementation.
- `contradiction` — behavior conflicts with the plan.
- `unapproved_scope` — new behavior exceeds the plan and necessary support.
  For shared behavior, identify which criterion requires it. A changed
  shared file alone is insufficient evidence.
- `planned_test_gap` — an assigned test or assertion is missing or fails
  to exercise the criterion at the required layer.

Allow equivalent implementations. Exclude unrelated pre-existing work and
speculation. Return `conformant` with coverage of every criterion and test,
`nonconformant` for actionable gaps, or `blocked` for insufficient evidence.

## Reviewer 2 — Original request and project quality

Supply the original request or ticket verbatim, clarifications, approved
scope decisions, exclusions and relevant repository findings. Independently
check them against the checkout. A derived plan cannot replace the brief.

1. Trace the requested outcomes, exclusions and mandatory rules through callers,
   changed code and tests. Catch omissions even when the plan missed them.
   Check correctness, failure handling, maintainability, security and privacy
   against project conventions and supported environments.
   Do the existing owner, precedents and actual callers justify where the
   change lives and any new abstraction?
2. For a claimed regression, show how a supported input, operation or failure
   reaches the changed decision, defeats existing safeguards and causes material
   harm. Check against the base. Identify the approved behavior at risk and
   whether narrowing the change would preserve it. An injected state alone
   proves only what follows it. Honor explicit recovery guarantees and rare
   reachable failures.
3. Credit existing checks that exercise the real path. For a coverage gap,
   name the required assertion or distinct material failure they would miss.
   Inspect test logic separately from evidence of execution.

Return `changes_required` for missing obligations or material defects
introduced or worsened here. Return `blocked` for unclear scope, a required
decision or missing evidence for a credible material risk. Return `verified`
when all outcomes are covered and no such finding remains. Separate unrelated
issues and limited advice with reasons they can wait. Omit speculation.

## Require both results

Record each role, session and model when exposed, base and reviewed source
identity, verdict, coverage and findings. Accept only `conformant` **and**
`verified` for the same complete revision. Block unavailable, incomplete,
stale or mismatched reviews. Never substitute self-review or count one
review twice. Return findings to the caller for independent assessment
before any correction. Keep fix history outside the fresh reviews.

For unchanged code, the caller may ask the original plan reviewer once to
reconsider a disputed finding with evidence. Only that reviewer can withdraw
it. Unresolved disputes block delivery. After any code or test change repeat
both full reviews. A material plan change needs user approval and fresh sessions.
