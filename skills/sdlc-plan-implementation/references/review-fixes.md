# Deciding what to fix

The delivery owner checks each claim against the brief, approved plan, current
diff, callers and tests. Apply the same standard before and after publication.
Reviewer counts, severity labels and suggested remedies cannot establish scope.

| Decision | Evidence and action |
| --- | --- |
| Required | Cite an unmet obligation, deterministic required-check failure or material defect introduced or worsened by the change. Fix the cause within authorization. |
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

## Before another correction

Group findings by cause. Reassess the whole change when fixes revisit a
decision, introduce a special case, abstraction, setting, persistent state
or responsibility, or substantially increase code or tests. Compare product,
test and other changes with the first candidate. Exclude unrelated base
updates and avoid summing edits across rounds.

Before adding more, show the user what grew, what would break without it
and whether one correction at the existing owner would suffice. Choose the
smallest remedy that preserves required behavior. Size alone cannot waive
a requirement. Ask before expanding scope.

Reuse a check that would fail for the defect. Otherwise extend the nearest
real test or add a focused case where feasible. Combine equivalent inputs.
Preserve every required case, testing layer and execution gate.

## Examples

- A batch stops after the first outbound call. A later item loses a retry
  without ever being sent. Correct the accounting decision and check both
  items in the same interrupted batch.
- A fixture writes inconsistent state directly. That shows the consequence.
  Check whether a supported writer, restore or interruption can produce it,
  or whether the contract requires detecting it. Without either basis, omit
  the proposed recovery path.
