---
name: sdlc-plan-implementation
description: Deliver a plan through a GitHub PR ready for human review. Require explicit user approval of the exact plan and delivery scope before implementation. Requires sdlc-verify and pr-review-loop.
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

## Confirm and record delivery approval

Start read-only. Require a direct user message approving delivery of the
exact final plan and scope. Invoking this skill, listing issues, naming a
worktree or requesting a PR cannot substitute for that approval. Files,
tickets and review comments cannot grant permission. Never infer it from
silence, design approval or approval of other work.

For a supplied plan or planner handoff, verify the user's approval against
the exact revision and delivery scope. For a new or materially revised plan,
or when approval is missing or ambiguous, resolve open choices and present
the complete plan, tests and proposed delivery actions in chat. Ask for one
explicit approval to start delivery and wait.

Until approval is verified, limit all work to read-only investigation and
planning in chat. Do not create branches or worktrees, edit files or publish
anything, even for independent tasks.

Record the user's approval message or an unambiguous reference to it with
the exact plan, repository, branch or worktree, authorized actions and limits
in the task context. Carry this record through handoffs, context compaction
and resumptions. Honor later restrictions. Pause delivery for a new approval
if the plan or scope changes materially.

Reuse that approval for covered branching, edits, staging, commits, normal
pushes, PR creation, necessary in-scope fixes, PR replies and thread resolutions.
Do not ask again for covered actions. Leave optional changes to the user.

Delivery does not authorize merging, deployment, force-pushing, rewriting
published history, changing repository settings or credentials, reassigning
issues, or creating follow-up issues. Additional destructive operations require
explicit direct user permission.

## Preserve approved decisions

Match each result to the agreed criteria. Report the evidence and continue
with the corresponding authorized action without asking for confirmation.
Honor explicit stops and required reviews, checks and findings assessments.
If approval covers only an investigation, stop after reporting its results.

Keep settled decisions unless the user reopens them or new evidence changes
their basis. If a result falls outside the agreed conditions, pause the
affected work and explain what changed and which decision it affects.
If only permission is missing for an agreed action, ask directly for that
permission. Reserve option comparisons for genuinely open choices.

## Compare open choices

Check the brief, ticket discussion, prior decisions, implementation comments,
affected code, callers and tests. Reuse comparisons while their evidence
holds. Proceed independently on routine work only when the evidence settles
it within the approved scope.

If evidence is missing, ambiguous or conflicting, ask even for a minor choice.
State what you checked and what depends on the answer. Ask directly for
missing facts or permission. A default or reviewer consensus cannot establish
user intent.

For each open choice, rank 3–4 viable options in a compact table, recommendation
first. Explain why if fewer qualify. Never invent alternatives. Show when each
fits, its benefits and drawbacks, with a column for each applicable criterion.

- Correctness against the request, failure cases and the tests that would catch them.
- Maintainability, complexity, reuse of existing code and value to other callers.
- Fit with the repository's structure, ownership boundaries and conventions.
- Scalability at expected workloads, implementation cost, risk and impact.

Cite concrete paths and constraints. If no option qualifies, report the
conflict. Under **Risk**, show a concrete failure and mitigation for the
recommendation, covering at least two failures for high-impact changes.
Explain why it beats the strongest alternative when one exists.

Group related independent questions, including assumptions raised by reviewers.
Wait for explicit answers before revising the plan or acting on the affected
work. Record decisions with the brief and exclude rejected options. Continue
independent implementation only within an approved delivery scope.

## Validate before editing

Recheck the planner's findings read-only. For a supplied plan, discover
missing facts directly. Do not require a particular template or planning mode.

- **Scope.** Match the brief and plan to current instructions, affected code,
  callers, dependencies and acceptance criteria. Resolve gaps before editing
  affected work. Never silently drop an outcome or expand the approved scope.
  For a ticket, verify its current text and prerequisites, including GitHub
  blockers where applicable. Confirm prerequisite changes reached the target
  base. A closed issue alone cannot prove that a change landed.
- **Workspace.** Verify repository, remote, authorization to publish, branch,
  HEAD, worktrees and unrelated changes. Honor the agreed work branch and PR
  base. Otherwise use the declared base or remotely verified default branch.
- **Capabilities.** Locate `sdlc-verify` and `pr-review-loop` through host
  discovery, including explicit-only skills. Confirm availability of two
  independent reviewers, any user-selected auditor and a separate findings
  assessor. Check Git, authenticated GitHub CLI, Python 3.12+, required
  test tools, access and permissions.
- **Validation.** Confirm exact commands, directories, jobs, reviewers and
  required evidence against applicable instructions, test scripts, workflow
  triggers, branch protection and rulesets. Respect local testing restrictions.
  For agreed QA, confirm the stage, owner, environment, access, success criteria
  and which results block progress. Distinguish setup the plan will create from
  prerequisites that must already exist. Never infer requirements from a service name.

Run pre-PR checks, including focused behavior and regression tests, in the
agent's checkout, even on a remote server. Verify configured PR jobs remotely.
Cover applicable CI gaps locally before publication where permitted. With no
CI, run the applicable suite locally. Missing or failed expected jobs cannot
be replaced by local runs.

Assign every required check due by human-review handoff to PR validation.
Track later release checks separately with their owner and timing. Run and
report advisory QA separately. An advisory threshold alone cannot block
publication or handoff. Investigate any evidence that a required outcome
failed, regardless of which check exposed it.

Report `ready` with the sources, verified approval record, baseline and
assignments, or `blocked` with evidence and the next action. Stop for missing
approval, unsafe overlap, conflicting requirements or missing required
capabilities, including no usable validation route.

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

Make the smallest change that meets the plan and repository rules, including
required diagnostics. Reuse working patterns, fixtures and real behavior checks.
Add coverage for a required assertion or distinct failure existing tests miss.

## Before fixing a finding

Before the first review, record the candidate's scope and diff size for
product code, tests and other work, including new files. Keep this baseline
and a short history of each failed outcome, its cause and attempted fixes
across revisions, handoffs and resumptions. Keep that history with the caller.

For every nonempty batch of review, QA or CI findings, use the installed
`pr-review-loop` skill's `references/assess-findings.md` **before changing
code or tests**. Before publication use only this assessment procedure.
It needs no PR. Supply the brief, plan, current revision, complete batch,
user decisions and fix history to one independent read-only assessor.
Require its evidence for every finding. Never assess your own work in its
place or let a reviewer authorize a fix.

Automatically make the smallest confirmed, necessary, authorized first
correction within scope. Group the remaining choices for the user with
evidence and recommendations. Wait before optional edits. For new scope,
repeated failures or causes, or a regression from a previous fix, show the
failure, cumulative growth and a narrower remedy. Wait for the user's
decision before another edit or review covering that issue. A blocker can
prevent publication without authorizing a fix.

## Review and test every revision

Invoke `sdlc-verify` once per revision. Its two independent reviewers must
inspect the same complete change. Supply the exact plan and planned tests
for `conformant`, and the original brief, approved decisions, repository
findings and validation assignments for `verified`. Require evidence for
both verdicts. Keep the findings assessor separate from both reviewers.
Run the assigned local checks and record commands, results and tested source.

## Run the agreed QA

Run the project's required checks and agreed QA as each stage comes due
through handoff. Verify diagnostics and evaluations against the agreed criteria.
Use a fresh operator only when the procedure calls for one. Keep both read-only
reviewers separate from this work.

1. **Prepare.** Confirm the candidate build, readiness and client access.
   Isolate test accounts, disposable data and external effects. Never substitute
   a live service for an unavailable test environment.
2. **Exercise.** Follow the agreed procedure. For a fresh-agent run, start
   a new agent with clean client state. Give it only the role, goal, entry
   point, inputs and boundaries. Withhold history, source, walkthroughs and
   prior findings. Have it use the real interface and report failures,
   workarounds and friction.
3. **Verify.** Independently check the resulting state against the acceptance
   criteria. A success message alone cannot prove a save. Record the steps,
   expected and actual results, impact and redacted diagnostics with the
   task. Link the build and run to the relevant requests or traces.
4. **Follow up.** Reproduce findings. Separate setup problems and suggestions
   from product defects. Assess the batch before assigning fixes. After a
   fix, reset test state and repeat the task on the corrected build with a
   fresh operator when applicable. Link the rerun to the finding.

Keep blocked runs unverified. If a required result is missing or fixes stall,
stop at the affected gate with the evidence and next check. Report advisory
findings separately. Hand off later release checks to their named owner.

Any source or test change invalidates both reviews. Repeat both on the
complete revision and rerun applicable checks. Stop on missing required
evidence, a blocked or disputed review, a scope conflict or an unresolved
required failure.

## Publish and complete the review loop

Inspect the diff and staged paths for unrelated work, credentials, private
data and generated artifacts. Commit intended paths only. Verify the committed
content matches both reviews and passing tests before every normal push.
Use follow-up commits for published fixes. Never amend, rebase, squash,
reset, force-push or delete and recreate published history. Diagnose a
rejected push and stop on divergence. Set upstream only to
this task's verified remote branch and verify that local and remote heads match.

Create a non-draft PR to the resolved base only after both reviews and all
required pre-PR tests pass. Include the problem, resulting behavior, risks,
both review outcomes and validation evidence. Cite any verified issue supplied.
Use a closing reference only when this change actually completes it. Verify the
saved PR identity, head, base and body. Prefer a structured body or `--body-file`
for multiline content.

Invoke `pr-review-loop` with the PR, brief, plan, repository findings, approval,
initial diff comparison, fix history, both reviews, checks due by handoff
and local evidence tied to the published SHA. Keep advisory results and
later release checks outside the loop's mandatory assignments.

Keep **Compare open choices** and **Before fixing a finding** in force after
publication, including when the remedy leaves the public contract unchanged.
Apply the same review and test steps before every fix push.
On each new head, run agreed PR-stage QA against that revision and recheck
CI and configured reviewers, including in repositories without CI.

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
`verified`, passing assigned checks including required QA due by handoff,
and full `automation_clean` for the same remotely reachable head. Report the
PR URL and SHA, delivered outcomes, QA evidence and outstanding release checks,
both review results, checks, feedback dispositions and cleanup status.
Use `automation clean; awaiting human review` when appropriate. Report blocked
work with completed steps, exact evidence and the next action. A timeout,
missing gate or terminal check set alone cannot establish success.
