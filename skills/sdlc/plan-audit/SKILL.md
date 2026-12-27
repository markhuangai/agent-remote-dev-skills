---
name: plan-audit
description: Check implementation and planned tests against an exact plan and base commit using a fresh read-only subagent. Use for plan conformance after implementation or a fix. Request coverage and code quality belong to sdlc-verify.
license: Apache-2.0
---

# Plan Audit

Decide whether the change conforms to the exact supplied plan. Leave the
original request and general quality review to a separate `sdlc-verify`
session. A standalone audit requires only the plan and repository evidence.

## Resolve the contract

Require the repository root, plan verbatim, exact locally resolvable base SHA,
branch and HEAD, complete committed/staged/unstaged/relevant-untracked state,
planned validation, and pre-existing baseline. Accept inline text, a readable
plan file, or the conversation plan explicitly identified by the caller. The
user's direct execution request can establish the plan; no planning-mode entry
or new approval cycle is required.

Inspect applicable instructions and use read-only Git operations to establish
the audit boundary. Return `blocked` if the plan, base, implementation boundary,
or authority to inspect is ambiguous. Ask only for an indispensable missing
contract input. Never fetch, edit, stage, commit, switch branches, run tests,
clean, or mutate external state.

## Delegate the review

The calling session launches one new read-only subagent through the active
CLI for each audit round. Disable conversation inheritance. Never fork the
parent's history, resume an earlier agent, or pass a conversation summary.
Leave model, provider and reasoning effort to the host. Use another channel
only when the user has explicitly configured it for audits under the same
isolation and evidence requirements. Never switch tools on failure.

Give the subagent only the verbatim plan and acceptance criteria, validation
assignments, repository root, exact base SHA, branch and HEAD, pre-existing
baseline, applicable restrictions, and the review instructions below. Exclude
implementation summaries, prior findings, suspected gaps and proposed fixes.
The auditor inspects the actual checkout, including staged, unstaged and
relevant untracked files. A separate checkout missing those changes cannot
establish conformance.

Tell the subagent it is the auditor. It must apply the read-only boundary,
check every criterion against the code and tests, and return the receipt
directly without delegating again. Wait for its actual result. Record launch
evidence and the session and model when exposed. Return `blocked` if a fresh
session without inherited history is unavailable, launch fails, or the result
is missing, incomplete or for different work. Never substitute self-review.

## Apply the conformance rubric

Permit only these categories:

- `missing_behavior`: a required plan item has no complete implementation path.
- `contradiction`: implementation conflicts with the supplied plan.
- `unapproved_scope`: material behavior exceeds the plan and its necessary support.
- `planned_test_gap`: required tests are missing or do not exercise the real criterion.

Use concrete repository evidence and exact plan criteria for each finding.
Distinguish implementation requirements from later delivery steps. Record
pending tests, publication and CI as later gates without certifying them.
For changes to shared behavior, identify the plan criterion that requires
them. Flag unnecessary new responsibilities as `unapproved_scope` even when
they were added to fix an earlier change. A shared file alone is insufficient evidence.
Illustrative snippets do not prohibit equivalent implementations. Exclude
pre-existing behavior, unrelated work and speculative extensions. Credit
existing tests that exercise the planned criterion at the required layer.
For a test gap, name the missing assigned check or assertion. Preserve
explicitly required cases. Inspect logic without running tests.

## Return a receipt

```text
verdict: conformant | nonconformant | blocked
auditor:
  session: <actual independent session identifier, or not exposed by host>
  model: <actual model, or not exposed by host>
base_sha: <exact SHA>
audited_state: <branch, HEAD, and full worktree summary>
coverage: <each plan criterion and the code or test evidence inspected>
findings:
  - plan_item: <exact requirement>
    category: missing_behavior | contradiction | unapproved_scope | planned_test_gap
    evidence: <file:line or other concrete evidence>
    gap: <observed mismatch>
    required_outcome: <minimum conformance result>
    guidance: <focused correction within scope>
summary: <evidence-backed verdict>
```

Return `conformant` only after checking every criterion with no unresolved gap.
Return `nonconformant` for evidenced, actionable gaps and `blocked` when the
contract, independent capability, or evidence is insufficient.

The caller owns fixes. If the implementation changes during or after review,
discard the stale verdict and start a fresh whole-plan audit. Keep the round
history and dispositions with the caller. For an unchanged implementation,
the caller may ask the original auditor to reconsider a disputed finding once
with evidence. Only that auditor can withdraw it. An unresolved dispute blocks
delivery. A material contract change needs the user's decision and a fresh audit.
