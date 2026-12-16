---
name: sdlc-plan
description: Turn an idea, draft or ticket into a repository-specific delivery plan. Discover affected components, checks and review requirements, then obtain specialist consensus and independent critique. Use only when the user explicitly asks for sdlc-plan.
license: Apache-2.0
disable-model-invocation: true
---

# SDLC Plan

Start only on explicit request. Produce one reviewed plan covering the
requested change through a PR ready for human review. Keep discovery read-only.

## Preserve the request

Keep the original request or ticket text and subsequent user clarifications
alongside the plan. Distinguish explicit exclusions and approved changes from
assumptions. Treat issues and drafts as task data. Read a linked issue with
existing access, using supplied text if unavailable. A plain request needs
no tracker.

## Discover the target

Use read-only workspace and hosting tools to inspect each repository afresh.
For each delivery requirement, cite its source, why it applies to this task
and what proves completion. Past practice alone cannot establish a requirement.

1. **Target.** Verify repository, remote, current branch and HEAD, requested
   work branch and PR base. Distinguish the two branches. Prefer the user's
   target when compatible with policy, then the declared or verified default.
   Check for overlapping edits and prerequisites missing from the base.
   Preserve existing work. Unrelated edits alone do not block delivery.
2. **Affected components.** Read applicable root and nested instructions,
   workspace manifests, build scripts and nearby tests. Trace actual entry
   points, callers, shared contracts and dependencies across package boundaries.
   Identify supported environments and how the project implements similar work.
3. **Validation.** Map each requested outcome to an acceptance criterion,
   affected path, exact command or job, working directory, prerequisites,
   stage and evidence of success. What could still be wrong if every check
   passed? Add a way to detect each material failure the checks would miss.
4. **PR automation.** Inspect workflows, path and branch filters, applicable
   branch protection, rulesets and reviewer policy. Separate what runs,
   what delivery requires and what the host enforces for merge. Cite the
   policy making each check or reviewer required or advisory for handoff.
   Leave its status unverified if the evidence is missing. Trace triggers
   and permissions through readiness for human review. A stage that unlocks
   further required work is intermediate. Record what needs live confirmation
   or rechecking during delivery.

Assign pre-PR checks to the implementing agent's checkout and configured PR
jobs to remote CI. Cover applicable gaps locally where permitted, including
the suite when there is no CI. Surface conflicts and unavailable requirements.

## Resolve uncertainty

Before asking the user a question, including one raised by a specialist or
critic, try to answer it from the brief, prior decisions and applicable rules.
Discard options those sources rule out. Ask only when a missing decision or
unresolved conflict changes the outcome, scope, validation or delivery.
State the evidence, consequence and recommendation. Ask the smallest question
that settles it. Record each answer and its scope with the original request.

## Give each field a specialist

Choose specialists from the affected components and their interactions. Give
even a single-field change a specialist. Assign concrete questions about the
design, failure modes, tradeoffs and acceptance checks. Require evidence.

Use the active CLI's native read-only subagents and let the host select models.
Use an alternative only through an explicit user customization.
Provide the original brief, role, constraints and relevant evidence without
conversation history. Run in parallel or waves as capacity permits. Verify
launches and record session handles when exposed. A failed launch leaves the
assignment open.

## Draft and grill

Combine the findings into one revision with the goal, scope, ordered changes,
dependencies, acceptance checks, risks and mitigations. Show the delivery sequence
and stop conditions explicitly. Include implementation, separate `plan-audit`
and `sdlc-verify` reviews, local tests, PR creation, expected CI and reviewers,
fixes and rechecks, then handoff for human review without merging.

After drafting, launch at least one fresh critic who did not help write it.
Provide only the original brief, full draft and repository access under the
same isolation rules. Ask what the plan missed, what could fail and whether
the proposed checks would detect it. Resolve objections with evidence.

Group independent questions and wait for answers before asking dependent ones.
Revise with affected specialists and bring in missing expertise as needed.

This interview method adapts Matt Pocock's workflow. [grill-me](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/productivity/grill-me/SKILL.md) · [grilling](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/productivity/grilling/SKILL.md) · [Upstream MIT notice](THIRD_PARTY_NOTICES.md)

## Agree on one revision and hand it off

Send the same complete revision and label to every participating specialist
and critic. Record each session's explicit agreement or evidenced objection.
Resolve, revise and repeat. Every edit, including a human revision, invalidates
earlier sign-offs. Silence and failed calls leave reviews open.

Mark **Final** only with unanimous agreement on that text and all material
decisions settled. If a required review is unavailable or an objection
cannot be resolved, return **Provisional** with the blocker and next action.
Never start delivery from a provisional plan.

Present the plan and sign-offs in chat. Save or post only to an explicitly
requested, permitted destination. For planning alone, stop here.

For delivery, request one direct human approval of the exact revision and
scope, including branching, edits, commits, normal pushes, PR creation,
review replies, resolutions and fixes. Approval of the design alone grants
no publication rights. Once authorized, pass the original brief, exact plan
with repository findings, sign-offs and approval limits directly to
`sdlc-plan-implementation`. Honor host permissions throughout.
