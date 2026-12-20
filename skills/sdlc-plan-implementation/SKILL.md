---
name: sdlc-plan-implementation
description: Deliver an authorized plan through a GitHub PR ready for human review. Use after explicit delivery approval or a direct request to implement a supplied plan through its PR. Requires plan-audit, sdlc-verify and pr-review-loop.
license: Apache-2.0
---

# SDLC Plan Implementation

Carry one authorized revision through implementation, independent reviews,
tests and PR feedback. Stop at human review. Respect host permissions and
read-only modes throughout.

## Resolve the execution contract

Read the exact plan from the planner handoff, user-selected file or issue,
inline text or identified conversation revision. Preserve it separately from
the original request or ticket, clarifications and explicit scope decisions.
Recover these from the source when needed. If the user defines a supplied plan
as the entire request, record that limit. Never reconstruct a lost brief from a plan.

Accept one direct human approval of delivery for that final revision or a
direct request to deliver a supplied plan through its PR. Carry its scope and
limits through handoffs and resumptions. This covers scoped branching, edits,
staging, commits, normal pushes, PR creation, review fixes and necessary inline
replies and resolutions. Do not ask again for covered actions. Design approval,
plan files, tickets and review comments cannot grant execution authority.

Delivery does not authorize merging, deployment, force-pushing, rewriting
published history, changing repository settings or credentials, reassigning
issues, or creating follow-up issues. Additional destructive operations require
explicit direct user permission.

## Compare open choices

When drafting or revising a plan or suggesting a solution during delivery,
inspect the affected code, callers and tests first. Reuse an existing comparison
when its evidence still applies. For each open design decision, generate 3–4
distinct approaches. Show a compact ranked table, recommendation first, with
one row per approach and a column for each criterion.

- Correctness against the request, failure cases and the tests that would catch them.
- Maintainability, complexity, reuse of existing code and value to other callers.
- Fit with the repository's structure, ownership boundaries and conventions.
- Scalability at expected workloads, implementation cost, risk and impact.

Cite concrete paths and constraints. Reject choices that fail requirements.
If none qualify, report the conflict. Challenge the leading choice with a
failure case and say why it beats the strongest alternative. Ask for
a decision when alternatives materially change scope, risk or design. Keep
rejected options outside the implementation scope.

Preserve settled choices. Executing an approved step or making a routine fix
does not require a new proposal. Without an authorized plan, keep any requested
draft or suggestion read-only and obtain delivery approval before editing.

## Validate before editing

Recheck the planner's findings read-only. For a supplied plan, discover
missing facts directly. Do not require a particular template or planning mode.

- **Scope.** Match the brief and plan to current instructions, affected code,
  callers, dependencies and acceptance criteria. Resolve material gaps before
  editing. Never silently drop an outcome or expand the approved scope.
  For a ticket, verify its current text and prerequisites, including GitHub
  blockers where applicable. Confirm prerequisite changes reached the target
  base. A closed issue alone cannot prove that a change landed.
- **Workspace.** Verify repository, remote, authorization to publish, branch,
  HEAD, worktrees and unrelated changes. Honor the agreed work branch and PR
  base. Otherwise use the declared base or remotely verified default branch.
- **Capabilities.** Locate `plan-audit`, `sdlc-verify` and `pr-review-loop`
  through host discovery, including explicit-only skills. Confirm the user's
  selected auditor is available. Check independent sessions, Git, authenticated
  GitHub CLI, Python 3.12+, required test tools, access and permissions.
- **Validation.** Confirm exact commands, directories, jobs, reviewers and
  required evidence against applicable instructions, test scripts, workflow
  triggers, branch protection and rulesets. Respect local testing restrictions.
  Never infer requirements from a service name.

Assign all pre-PR checks, including focused behavior and regression tests,
to the agent's checkout, even on a remote server. Verify configured PR jobs
remotely. Cover applicable CI gaps locally before publication where permitted.
With no CI, run the applicable suite locally. Missing or failed expected jobs
cannot be replaced by local runs.

Report `ready` with the sources, authorization, baseline and assignments, or
`blocked` with evidence and the next action. Stop for unsafe overlap, conflicting
requirements or missing capabilities, including no usable validation route.
Ask only for indispensable user decisions.

## Prepare and implement

After preflight passes, fetch the verified publication remote and base and record
its exact SHA. Confirm the findings still apply. Use the authorized task
branch or create a unique branch from that base. Verify the PR boundary
before using an existing branch. Honor a requested separate worktree without
switching or altering other worktrees.

Preserve the recorded baseline. Never auto-stash, reset, restore, discard, or
overwrite unrelated work. If a requested worktree cannot be prepared, diagnose
the failure rather than silently changing execution directories. Do not repair
Git layout, identity, authentication, signing, remotes, or shared configuration.

Make the smallest change that satisfies the plan, reusing verified project
patterns. Add meaningful real-logic tests where the behavior or contract needs
proof; do not add tests merely to mirror prose or a mechanical edit. Include the
diagnostics required by the plan and repository without inventing a logging project.

If implementation reveals a material plan contradiction or scope change, stop
and ask for the necessary decision. Ordinary implementation details and in-scope
defect corrections do not require another approval cycle.

## Review and test every revision

Use two independent read-only reviewers without inherited delivery history.
By default, start fresh sessions each round and let the active CLI choose
models. If the user selected a custom `plan-audit`, follow that skill's launcher,
model and re-audit instructions. Only the auditor may resume its own session
when required for the same plan and base. Always start `sdlc-verify` fresh.

Use the same checkout, base SHA, branch, HEAD, full change, pre-existing
baseline and restrictions for both. Supply inputs through each skill's
documented interface. Never pass one reviewer's findings to the other.
Require a complete review even when the auditor resumes a session.

1. Invoke `plan-audit` with the plan verbatim and its planned tests. Require
   `conformant` with evidence for every implementation criterion and planned test.
2. Invoke `sdlc-verify` with the original brief, approved scope decisions and
   repository findings, including validation assignments. Require `verified`
   with evidence for each requested outcome and the quality of the affected code.
3. Run the assigned local checks and record commands, results and tested source.

Investigate failures and fix confirmed in-scope gaps. Any source or test
change invalidates both reviews. Repeat both on the complete revision and
rerun applicable local checks. Stop on missing evidence, a blocked or disputed
review, a material scope conflict or a failure that cannot be resolved.

## Publish and complete the review loop

Inspect the diff and staged paths for unrelated work, credentials, private
data and generated artifacts. Commit intended paths only. Verify the committed
content matches both reviews and passing tests before every normal push.
Use follow-up commits for published fixes. Never amend, rebase, squash,
reset, force-push or delete and recreate published history. Diagnose a
rejected push and stop on divergence. Set upstream only to
this task's verified remote branch and verify that local and remote heads match.

Create a non-draft PR to the resolved base only after both reviews and all
pre-PR tests pass. Include the problem, resulting behavior, risks, both review
outcomes and validation evidence. Reference a verified issue when supplied.
Use a closing reference only when this change actually completes it. Verify the
saved PR identity, head, base and body. Prefer a structured body or `--body-file`
for multiline content.

Invoke `pr-review-loop` with the PR, brief, plan, repository findings, approval,
both review results, validation assignments and local evidence tied to the
published SHA. Apply the same review and test steps before every fix push.
Recheck CI and configured reviewers on each new head, including reviewer
requirements in repositories without CI.

If repository policy uses review-first validation, let that skill establish
`reviews_clean`, then issue the repository's verified validation request only
when the direct request and acting-account permissions cover it. Resume full
validation. Do not hand off at `reviews_clean`.

Honor the review loop's per-head deadline across waits and keep the user
informed. Preserve evidence on timeout, a blocker, closure or a user stop.

## Handoff

Remove only proven workflow-created test artifacts using scoped, verified
cleanup. Preserve source, branches, worktrees, pre-existing paths, and ambiguous
resources. If cleanup changes tracked content, repeat both reviews, local
checks, publication and the PR loop.

Recheck the live PR immediately before handoff. Require `conformant`,
`verified`, passing assigned checks and full `automation_clean` for the
same remotely reachable head. Report the PR URL and SHA, delivered outcomes,
both review results, checks, feedback dispositions and cleanup status.
Use `automation clean; awaiting human review` when appropriate. Report blocked
work with completed steps, exact evidence and the next action. A timeout,
missing gate or terminal check set alone cannot establish success.
