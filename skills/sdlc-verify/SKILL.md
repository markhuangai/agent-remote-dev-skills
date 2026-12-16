---
name: sdlc-verify
description: Independently review a change against the original request and the target repository's quality requirements. Use before publishing a PR or fix, or for standalone read-only verification. Plan conformance belongs to plan-audit.
license: Apache-2.0
---

# SDLC Verify

Determine whether the change delivers the requested outcomes and meets the
quality requirements of the affected components. The caller owns fixes and
test execution.

## Start a separate review

For every round, launch a new read-only subagent in the active CLI with
conversation inheritance disabled. Let the host choose the model and effort.
Never reuse the planner, implementer or plan auditor. Use another channel
only through explicit user configuration with equivalent isolation.

Give the reviewer only these instructions and the following inputs:

- The original request or ticket text, user clarifications, approved changes
  to scope and explicit exclusions. Preserve the user's words. A derived plan
  cannot replace a missing request.
- Repository findings from planning when available, applicable restrictions,
  and the validation assignments. Confirm them against the checkout.
- Repository root, exact base SHA, branch and HEAD, and any pre-existing work
  to exclude. Review the complete change, including staged, unstaged and
  relevant untracked files in that checkout.

Exclude implementation summaries, other reviewers' conclusions and suggested
fixes. Ask the reviewer to return its own evidence directly. It must not
delegate, run tests, edit files or mutate Git or external state.

## Review the actual behavior

1. Derive the expected outcomes from the request and approved clarifications.
   Trace each through callers, changed code and tests. Flag omitted behavior
   even when the plan never mentioned it. Respect explicit scope decisions.
2. Inspect the affected paths for correctness, regressions, failure handling,
   maintainability and applicable security and privacy requirements. Use the
   project's conventions and supported environments. Exclude unrelated
   pre-existing issues and stylistic preferences.
3. Check whether real tests or other assigned checks would detect the relevant
   failures. Identify important gaps even if every planned test exists.
   Distinguish inspected test logic from passing execution evidence.

## Return a decision

Record the reviewer launch and session when exposed, base SHA, reviewed
source state, evidence per requested outcome and quality checks performed.
For each finding, give the trigger, consequence, file and line evidence, and
minimum correction or decision needed. Separate optional suggestions.

- `verified` — every outcome is covered and no material finding remains.
- `changes_required` — evidence shows a gap the caller can fix within scope.
- `blocked` — the request, scope or evidence is unclear, a finding needs a
  scope decision, or an independent review cannot be completed.

The caller must reject a missing, incomplete or stale result. Never substitute
self-review. After any change, verify the complete new state from scratch.
