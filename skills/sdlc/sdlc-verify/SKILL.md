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

1. Trace the requested outcomes, exclusions and mandatory rules through callers,
   changed code and tests. Catch omissions even when the plan missed them.
   Check correctness, failure handling, maintainability, security and privacy
   against project conventions and supported environments.
2. For a claimed regression, show how a supported input, operation or failure
   reaches the changed decision, defeats existing safeguards and causes material
   harm. Check against the base. Identify the approved behavior at risk and
   whether narrowing the change would preserve it. An injected state alone
   proves only what follows it. Honor explicit recovery guarantees and rare
   reachable failures.
3. Credit existing checks that exercise the real path. For a coverage gap,
   name the required assertion or distinct material failure they would miss.
   Inspect test logic separately from evidence of execution.

## Return a decision

Record the reviewer launch and session when exposed, base SHA, reviewed
source state, evidence per requested outcome and quality checks performed.
Group variants by cause. Cite the requirement or trigger, consequence,
file and line evidence, and minimum outcome needed at the existing owner.

- **Required** — a missing obligation or a material defect introduced or
  worsened by the change. Return `changes_required` for settled in-scope fixes.
  State the minimum outcome. The caller checks authorization and prior fixes
  before editing.
- **Unrelated** — report separately any confirmed pre-existing issue outside
  scope that the patch did not worsen. It adds no fix or test requirement.
  A failing mandatory check still blocks delivery.
- **Advisory** — show a concrete, limited impact and why it can wait.
- **Rejected** — omit speculative extensions, disproved claims and preferences.
- **Unresolved** — return `blocked` for an incomplete review, unclear scope,
  a remedy that needs a user decision or missing evidence for a credible
  material risk. Name the missing fact or decision.

Return `verified` when all outcomes are covered and no required or unresolved
finding remains. Advice alone never requires an edit or another review.

The caller must reject a missing, incomplete or stale result. Never substitute
self-review. After any change, verify the complete new state from scratch.
