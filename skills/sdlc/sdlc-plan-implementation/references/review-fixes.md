# Deciding what to fix

The delivery owner makes two decisions before and after publication. What
blocks delivery? Which changes has the user authorized? Check the original
brief, approved plan and later user decisions against the base, diff, callers
and tests. Reviewer votes, severity labels and suggested fixes grant no authority.

## Does the finding block delivery?

| Decision | Evidence and action |
| --- | --- |
| Required | Cite an unmet obligation, deterministic required-check failure or material defect introduced or worsened by the change. Hold the affected gate and check authorization below. |
| Unrelated | Show that the issue falls outside the approved work and the patch did not worsen it. Report it separately without edits or another round. A failing required check still blocks delivery. |
| Advisory | Show the concrete, limited impact and why deferral is safe. Report it without editing or starting another round. |
| Rejected | Existing safeguards cover the case, evidence contradicts it, or it rests on unsupported behavior or preference alone. Explain and leave the code alone. |
| Unresolved | A credible material risk lacks decisive evidence or needs a scope decision. Investigate the missing fact, then stop at the affected gate if still open. |

For a defect, trace a supported input, operation or failure through the changed
decision. Show why current protections allow a consequential wrong result.
Use a reproduction or decisive code evidence. A rare reachable failure counts.
An explicit acceptance criterion applies even without an incident.

Respect the auditor's dispute procedure. Never waive a required verdict,
silently downgrade a disputed blocker or implement a speculative workaround
to get approval. Keep dispositions with the caller, outside fresh reviews.

## May we change code or tests?

Group findings by failed outcome and cause. Check the history before acting.
Pause for a user decision before a second correction for the same failure
or cause, or to repair a regression from a previous fix. A new symptom can
come from the same decision. Sharing a file alone does not establish a link.

When fixes revisit a decision, add a mechanism or substantially grow the
diff, compare product, test and other changes with the first candidate.
Exclude unrelated base updates and avoid summing edits across rounds.

For a first correction, name the approved behavior that would fail without
it. If the patch caused the defect, check whether narrowing the patch would
preserve the requirement and restore previous behavior. Prefer that remedy
when authorized. A dependency on shared code does not authorize redesigning
it. Ask before adding a new responsibility, expanding scope or including an
unrelated fix, even when a required check is red.

When asking, show the evidence, cumulative growth, smallest safe option and
trade-offs. Wait for an explicit answer before editing code or tests for
that issue or starting another round. Record and follow the decision within
its limits. Continue independent approved work. If the user declines the
fix, keep any unsatisfied requirement blocking delivery.

Reuse a check that would fail for the defect. Otherwise extend the nearest
real test or add a focused case where feasible. Combine equivalent inputs.
Preserve every required case, testing layer and execution gate.

## Examples

- A preference must survive restart. A change to the shared writer breaks
  ordinary uploads. Check whether saving just the preference through the
  existing writer suffices. If a previous fix now breaks deletes, pause
  before adding another storage mechanism or regression test.
- A required billing test also fails on the unchanged base of a display-only
  PR. Report the blocker and ask whether to wait for a separate fix or expand
  this PR. Leave billing code and tests untouched pending approval.
- A batch stops after the first outbound call. A later item loses a retry
  without ever being sent. Correct the accounting decision and check both
  items in the same interrupted batch.
- A fixture writes inconsistent state directly. That shows the consequence.
  Check whether a supported writer, restore or interruption can produce it,
  or whether the contract requires detecting it. Without either basis, omit
  the proposed recovery path.
