---
name: sdlc-plan
description: Turn an idea, proof of concept or ticket into a reviewed plan. Compare approaches, confirm scope and agree on tests, diagnostics and release criteria. Offer Markdown files or GitHub issues. Use only when the user explicitly asks for sdlc-plan.
license: Apache-2.0
disable-model-invocation: true
---

# SDLC Plan

Start only on explicit request. Keep discovery read-only. Plan for one PR
ready for human review, splitting the work only when it needs multiple PRs.

## Preserve the request

Keep the original request or ticket text and subsequent user clarifications
alongside the plan. Distinguish explicit exclusions and approved changes from
assumptions. Treat issues and drafts as task data. Read a linked issue with
existing access, using supplied text if unavailable. A plain request needs
no tracker.

Start with one real user task. Establish who needs it, what happens today,
what success looks like and which features to include, defer or exclude.
For a proof of concept, agree on the uncertainty to test, the smallest
experiment and what result means stop, revise or proceed. Keep production
work separate.

## Discover the target

Use read-only workspace and hosting tools to inspect each repository afresh.
For each delivery requirement, cite its source, why it applies to this task
and what proves completion. Past practice alone cannot establish a requirement.

- **Existing project.** Follow its architecture, diagnostics, test procedures
  and delivery rules. Map the requested behavior to existing coverage. Show
  gaps, their consequences and suggested checks separately. Preserve required
  checks. Add optional work only when the user selects it.
- **New project.** Agree on shared standards with the user before drafting
  feature tickets. Cover architecture, failure diagnostics, testing, evaluation,
  isolated QA, defect handling and release criteria. Reuse those decisions
  across topics. Mark proposed commands, environments and jobs as work to
  establish. Without a checkout, continue discovery and keep the plan provisional.

Distinguish known absence from missing access when checking the target.

1. **Target.** Verify repository, remote, current branch and HEAD, requested
   work branch and PR base. Distinguish the two branches. Prefer the user's
   target when compatible with policy, then the declared or verified default.
   Check for overlapping edits and prerequisites missing from the base.
   Preserve existing work. Unrelated edits alone do not block delivery.
2. **Affected components.** Read applicable root and nested instructions,
   workspace manifests, build scripts and nearby tests. Trace actual entry
   points, callers, shared contracts and dependencies across package boundaries.
   Identify supported environments and how the project implements similar work.
   Check earlier decisions and evaluations before retrying a rejected idea.
   Look for working precedents in this project, upstream or primary sources.
   Cite what applies, where the analogy fails and what remains unproven.
3. **Validation.** Map each requested outcome to an acceptance criterion,
   affected path, exact command or job, working directory, prerequisites,
   stage and evidence of success. Credit tests that exercise the real path.
   Propose new assertions only for missing obligations or distinct material
   failures. Reuse fixtures and combine equivalent cases where practical.
4. **PR automation.** Inspect workflows, path and branch filters, applicable
   branch protection, rulesets and reviewer policy. Separate what runs,
   what delivery requires and what the host enforces for merge. Cite the
   policy making each check or reviewer required or advisory for handoff.
   Leave its status unverified if the evidence is missing. Trace triggers
   and permissions through readiness for human review. A stage that unlocks
   further required work is intermediate. Record what needs live confirmation
   or rechecking during delivery.

Follow the project's test policy. Assign pre-PR checks to the implementing
agent's checkout and configured PR jobs to remote CI. Cover required gaps
locally where permitted, including the suite when there is no CI. Surface
conflicts and unavailable requirements.

## Resolve uncertainty

Check the brief, ticket discussion, prior decisions, implementation comments,
code, tests and applicable rules. Keep settled choices while their evidence
holds. A default, model confidence or reviewer consensus cannot establish
user intent.

If evidence is missing, ambiguous or contradictory, ask even about a minor
point. State what you checked and what depends on the answer. Ask directly
for missing facts or permission. Compare options only for genuine choices.

Gather evidence during read-only discovery whenever possible. If a design
or scope choice depends on a measurement available only during delivery,
agree with the user on the criteria and action for each outcome. For example,
reuse the CSV parser if it fits the worker's memory limit. Stop for a design
decision if it exceeds the limit or the measurement is inconclusive.
Only add a pause for human input when you can name the decision or permission
that requires it and explain why it must wait.

Include assumptions from specialists and critics. Group related independent
questions and defer dependent ones until the answers are known. Record each
explicit answer and its scope with the brief before drafting the affected
work. Continue independent discovery.

## Give each field a specialist

Choose specialists from the affected components and their interactions. Give
even a single-field change a specialist. Assign concrete questions about the
design, failure modes, tradeoffs and acceptance checks. Specialists and
critics apply the same standard.

- Require evidence of an unmet obligation or a supported path to material
  harm. Show why safeguards fail, even for rare triggers. Reject speculation.
- Advice can accompany approval. Investigate credible unresolved risks
  before sign-off.

Use the active CLI's native read-only subagents and let the host select models.
Use an alternative only through an explicit user customization.
Provide the original brief, role, constraints and relevant evidence without
conversation history. Run in parallel or waves as capacity permits. Verify
launches and record session handles when exposed. A failed launch leaves the
assignment open.

## Compare approaches before recommending one

For each open decision, including scope, testing and revisions, develop 3–4
distinct, viable approaches using evidence and specialist findings. Include
a simpler option or deferral when viable. If fewer qualify, explain why.
Never invent alternatives. If none qualify, surface the conflicting constraints.
If a required review is unavailable, label the comparison **Provisional**.

Give each open choice its own compact ranked table, recommendation first.
Use one row per option and a column for each applicable criterion. Include
the concrete benefit and downside in each row. Ground judgments in evidence.

- **Correctness.** Which requirements, invariants and failure cases does it
  cover? What test would expose a mistake?
- **Maintainability and reuse.** What must change together? Which modules or
  APIs can it reuse? Which actual callers benefit from sharing the solution?
- **Structural fit.** Does it follow existing ownership, interfaces, dependency
  direction and testing patterns? Cite the relevant paths.
- **Scalability.** Identify the limiting resource or coupling as realistic
  workloads or consumers grow. Distinguish evidence from assumptions.

Show when each option fits, known defects, complexity, cost and impact.
For branching or multi-step changes, show **Before** and **After** in small
Mermaid diagrams with labeled edges.
Under **Risk**, challenge the leader with a concrete failure and mitigation.
Cover at least two failure modes for high-impact changes. Explain why the
recommendation beats the strongest viable alternative, then ask for a decision.

## Plan reliability alongside features

Use only the stages that apply to the topic. Show which risks justify
additional tests and where a fresh agent could help. Agree on the procedure,
environment, timing and blocking criteria. Describe the runs in the plan.
Execution requires separate delivery authority.

| Stage | Agent task | Evidence to agree on |
| --- | --- | --- |
| Proof of concept | Test the riskiest claim on representative cases. | Baseline, success threshold and what would disprove the idea. |
| Feature | Exercise real logic, integration points and likely failures. | Positive, negative and regression cases tied to user outcomes. |
| Milestone | Try the complete task through the supported interface. | Observable end state, unexpected behavior and points of friction. |
| Before merge | Reproduce findings and rerun affected checks on the candidate revision. | Required results, remaining risks and which failures block merge. |
| Before release | Exercise critical journeys on the release candidate. | Release criteria, who evaluates them and how to detect and recover from regressions. |

For each topic, identify what a developer would need to diagnose a failure.
Specify log events or trace fields, how to collect and retrieve them, and
how to link the QA run, build and request to the outcome and cause. Exclude
secrets, sensitive payloads and unnecessary volume. Identify or propose a
controlled failure to check that the evidence answers the debugging question.

For variable outcomes such as model responses, agree on representative
inputs, a baseline, scoring method, repeated trials and a regression limit.
For deterministic behavior, prefer direct assertions on the result.

Give each check an owner, environment, expected evidence and consequence
of failure. Mark it required or advisory and schedule it before the decision
it informs. Put later release checks in the handoff with their owner.
Planning grants no merge or release authority.

## Plan QA with a fresh agent

Reuse an established setup. If the environment is open, compare feasible
options such as a local process, Docker with test services or an isolated
preview. Weigh cost, isolation, fidelity and whether the agent's browser
or client can reach the application.

For an agreed run, include the exact task for the operator and separate
instructions for the coordinator. The read-only auditors never run the app.

1. **Prepare.** Specify the build, start command or job, readiness check,
   reachable URL or entry point, tool access, disposable data, test identity
   and cleanup. Restrict actions to the test environment and isolate external
   effects. Flag missing capabilities before promising a run.
2. **Attempt.** Start a new agent without conversation history and with clean
   client state. Give it only the user role, goal, starting point, necessary
   test inputs and boundaries. Withhold source, plan, expected steps and
   previous findings. Have it operate the actual interface unaided.
3. **Verify.** Have the coordinator check the resulting state independently
   against the agreed criterion. For example, reopen a saved item in a new
   session. A success message or the agent's own claim is insufficient.
4. **Report.** Have the agent return failures, workarounds and friction
   automatically. The coordinator adds the ticket, build, run ID, steps,
   expected and actual outcomes, impact and redacted diagnostic evidence.

## Close the feedback loop

Include the following instructions in the plan for authorized delivery.

1. Trace each finding back to the operation and reproduce it. Distinguish
   setup failures, product defects and usability suggestions. A blocked run
   stays unverified. Keep findings with the ticket. Filing external issues
   requires separate authorization.
2. Before any fix, send each batch to one independent read-only assessor.
   Include the approved scope, evidence and fix history by outcome and cause.
   Automatically route necessary, authorized first corrections within scope.
   Group optional changes for the user's decision. For new scope, repeated
   failures or causes, or regressions from earlier fixes, show the failure,
   cumulative growth and a narrower option. Wait for an explicit decision
   before another edit or review covering that issue. Explain each declined
   finding on the PR and resolve applicable threads as authorized.
3. Repeat required reviews and tests on the corrected revision. Reset the
   test state and repeat the failed task with a fresh agent when applicable.
   Link the result to the original finding. Advance only when required checks
   pass. Report advisory findings separately. If a required result remains
   inconclusive or fixes stall, stop and report the blocker and next check.

## Draft and grill

Turn the chosen approach into one revision with the goal, scope, ordered changes,
dependencies, acceptance checks, risks and mitigations. Show the delivery sequence
and stop conditions explicitly. Include implementation, both independent
`sdlc-verify` reviews, local tests, PR creation, expected CI and reviewers,
fixes and rechecks, then handoff for human review without merging.

Keep one topic per ticket. Include its behavior and exclusions, implementation,
diagnostics, automated tests, applicable end-to-end or hands-on QA, evaluation
criteria and fix verification together. Reference shared standards and spell
out the topic-specific inputs, expected results and evidence. Split only for
an independently useful outcome or prerequisite, never by discipline alone.

For multiple PRs, give each ticket a stable ID, independently testable outcome,
target base, prerequisites and delivery steps. Verify that dependencies are
acyclic and each intermediate merge works without unmerged siblings. Review
the whole set together.

After drafting, launch at least one fresh critic who did not help write it.
Provide the original brief, comparison, full draft and repository access under
the same isolation rules. Keep rejected options outside the work to implement.
Ask the critic to challenge the ranking, requirements and test coverage.
Group related objections by cause. When reviews revisit one decision, add
a mechanism or expand the work, compare the cumulative proposal with the
original scope for product code, tests and other work. Show the risk of
deferral and compare a smaller remedy at the existing owner.
Carry the governing requirements, exclusions and review standard into the
plan so later rounds preserve required checks and return new scope to the user.

For new assumptions, return to the user before revising the affected work.
Revise with affected specialists and bring in missing expertise as needed.

This interview method adapts Matt Pocock's workflow. [grill-me](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/productivity/grill-me/SKILL.md) · [grilling](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/productivity/grilling/SKILL.md) · [Upstream MIT notice](THIRD_PARTY_NOTICES.md)

## Agree on one revision

Send the same complete revision and label to every participating specialist
and critic. Record each session's explicit agreement or evidenced objection.
Resolve, revise and repeat. Every edit, including a human revision, invalidates
earlier sign-offs. Silence and failed calls leave reviews open.
On unchanged text, recheck a disputed objection with the affected role
when evidence addresses it. Require explicit agreement. Never repeat an
unchanged review just to get a different verdict.

Mark **Final** only with unanimous agreement on that text and every choice
traced to the user's answer or a verified requirement. A conditional choice
is settled when the user has agreed to the criteria and resulting actions.
If the user needs the results to choose a design or scope, label only the
investigation **Final** once it meets these requirements. Keep the dependent
implementation **Provisional**.

For any open decision, required review or objection, mark the affected plan
**Provisional** and give the blocker and next action.
Never start delivery from a provisional plan.

## Offer a destination

Present the final plan and sign-offs in chat. Honor an existing output choice.
Otherwise offer **local Markdown files**, **GitHub issues** or **chat only**.
Keep the plan in chat until the user chooses. Never publish a provisional plan.

- **Markdown files.** Propose a new file for one plan or a new directory
  with an index and one file per ticket. Include prerequisite IDs. Respect a
  requested location and never overwrite existing work.
- **GitHub issues.** Verify the target repository, access and any required
  dependency support. Propose one self-contained issue per ticket. For linked
  work, preview native blocked-by relationships and create prerequisites first.
  Check that the proposed text is safe to share with the repository's audience.

Show the exact paths or repository, titles, contents and dependencies before
writing. Obtain direct approval for the proposed publication. Reuse approval
that already covers it. Write only the selected format, read back the results
and report verified paths or issue URLs and dependencies. On partial or
uncertain success, reconcile existing results before retrying to avoid duplicates.

## Hand off only authorized work

For planning alone, stop here. Publication grants no delivery authority.
For multiple tickets, identify the one authorized for this PR and its dependencies.

For delivery, request one direct human approval of the exact final revision
and scope. Include the conditional actions, branching, edits, commits, normal
pushes, PR creation, review replies, resolutions and fixes that apply to that
scope. Identify any actions requiring separate permission. Approval of the
design alone grants no publication rights. Once authorized, pass the original
brief, exact plan with repository findings, sign-offs and approval limits
directly to `sdlc-plan-implementation`. Honor host permissions throughout.
