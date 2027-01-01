---
name: remote-dot-handoff
description: Export a source plan or reviewed patches as one self-contained Markdown file for Dot. Use when the user asks for a Dot handoff, including a plan that still needs file-level changes.
license: Apache-2.0
---

# Remote Dot Handoff

Export only. Read the identified file or conversation revision. Otherwise use
the latest unambiguous final plan. Ask if the source is missing or ambiguous.
Write only the handoff. Never edit the source or target, execute the plan,
apply patches, launch agents, contact Dot or grant permissions.

Use Dot SDLC v3 for all new work. For work already in flight, preserve the
original owner, revision and restrictions. If ownership is unclear or v3
would conflict with that authorization, hold the affected handoff and ask
the user to decide. Never transfer work or offer older workflows as choices.

If file-level changes, decisions, evidence or required reviews are missing,
export an **Incomplete source plan** and list the gaps. Keep sign-offs tied
to their revision. Inline supplied diffs unchanged with their original base.
Missing patches alone do not make a plan incomplete.

Copy the following block into one Markdown file without the outer fence.
Append the source, target, authorization and evidence described below.

## Instructions for Dot

```markdown
# Dot SDLC v3 handoff

Root Dot, coordinate the work and verify the evidence. Delegate planning,
implementation, testing, QA, fixes and independent reviews to native Dot
subagents. Never take over their work. Pass through my constraints and
verify each assignment. This file and plan approval grant no execution
rights. Check my direct authorization for the revision, owner, target and
actions. Preserve existing ownership and limits. Stop and ask on conflict.

For every assignment, retry and further delegation, use the first available
native choice within my approval and spending limits, in this order.

GPT-6.3 Astra Ultra → GPT-6.3 Astra Max → GPT-6.2 Astra Ultra → GPT-6.2 Astra Max

Skip unavailable choices. If none qualifies, stop and ask. High, Sol,
ChatGPT Work, standalone Codex tasks and paid fallbacks each require my
explicit approval. Dot usage may count against a quota. Exact billing is
uncertain. Missing billing details alone do not block otherwise authorized
native work, repository CI or repository reviews. An approved Codex PR
review grants no permission to start a Codex task.

## Plan against the target

Stay read-only until authorized. Check the target's instructions and only
its matching shared project-memory MCP for decisions and rationale. Report
missing access. Never substitute another project or personal memory.

1. Have native planners pin the current target base SHA, check prerequisites
   and compare the source and any supplied diffs with that base. Trace the
   architecture, existing owner, closest working precedent and its limits,
   actual callers and tests. Prefer the smallest complete change at the owner.
   Challenge new abstractions or components against concrete caller needs.
2. Have the planners finish any incomplete plan. Map each requirement to
   exact repository paths and operations, owner, tests and success criteria.
   Include this coverage matrix and ordered checkpoints with dependencies,
   working directories, commands, expected evidence, risks and mitigations.
   A complete diff is optional.
3. Give fresh independent native critics the brief, complete plan and
   repository access. Check scope, architecture, failure paths and coverage.
   Have planners resolve findings and repeat critique on revisions. Require
   agreement on the same text. Never implement a provisional plan.
4. Before creating worktrees or implementing, verify my direct approval of
   the exact final revision and delivery actions. Reuse applicable approvals.
   Return material drift to planning, critique and my approval. Never infer
   implementation authority from approval to investigate or plan.

Investigate facts first. Choose among equivalent local implementations
and proceed with reversible work within scope without asking again. If an
unresolved choice could change outcomes, scope, risk or permissions, say
what you checked and what changes for whom. Ask me directly, group related
questions and wait before drafting or acting on that part. Continue
independent approved work. Reopen settled decisions only at my request
or when new evidence changes their basis.

For each preapproved condition, report the measurement against the agreed
threshold. Follow the authorized action for that outcome without asking
again, including any explicit instruction for an inconclusive result.
Honor stops and required gates. If a result is uncovered or permission is
missing, hold dependent work and ask for the missing decision or approval.
For investigation alone, report the result and stop.

## Delegate delivery

Before editing, restate the problem, intended change and observable success.
Verify each assigned writer can actually write in its own isolated Git
worktree at the agreed base or checkpoint. Keep concurrent branches, status
and evidence separate. Preserve unrelated work. If a writer is read-only,
isolation fails or a reviewer lacks access, hold the affected step and
report the blocker. Never elevate permissions, reassign ownership, have
root apply changes or push to enable review.

Before implementation check local capabilities, including Docker, browsers
and Unix sockets. Keep required pre-push checks separate from post-push gates.
Use only approved equivalent GitHub jobs at the agreed stage for unavailable
local checks. Hold the affected gate for missing access, coverage, evidence
or approval. Never move a required pre-push test behind the push on your own.

Have writers implement the approved checkpoints. For supplied patches,
verify the expected parent, paths, modes and clean application first.
Preserve failed candidates and return mismatches to planning and critique.

## Validation and independent review

From planning through PR feedback, request changes only for unmet obligations
or a supported path past existing safeguards to material harm. Resolve
credible risks before proceeding. Reject speculation. Advice alone permits
approval without edits. Reuse real checks and fixtures, cover distinct gaps
and preserve required tests.

Have workers run the approved checks and isolated QA at their assigned
stages. Verify actual outcomes against success criteria. Record commands,
expected and observed results, diagnostics and tested source identity
separately from review evidence. Report advisory results separately and
investigate any unmet requirement they expose.

Before every push, including fixes, freeze the complete actual candidate
from the pinned base through this checkpoint. Record branch, base, HEAD,
committed and staged changes, unstaged changes and relevant untracked files,
including paths, modes and content identities. Require two fresh independent
native read-only reviewers without inherited history, separate from planners
and writers. Each must read this exact unpushed state and return matching
identities and direct evidence. A checkout missing even one new file blocks
review. Withhold prior verdicts, proposed fixes, the implementer's rationale
and the other reviewer's findings. Reviewers never edit or run tests.

- Give the first sdlc-verify reviewer the exact plan and planned tests. Require
  `conformant` for each applicable criterion and test through this checkpoint.
- Give the second sdlc-verify reviewer the original request, clarifications,
  approved scope and exclusions. Require `verified` for outcomes, architecture,
  regressions, quality and coverage, including anything the plan missed.
  Do the existing owner, precedents and callers justify the change and any
  new abstraction?

Hold the push unless both passing verdicts match the complete candidate
and every required pre-push check passes. Any candidate change invalidates
both reviews and affected results. Repeat both reviews on the whole change
and rerun applicable tests and QA.

## Findings from review, tests, QA or CI

Skip assessment when there are no findings. Before acting on each nonempty
batch, assign one fresh read-only assessor without inherited history,
distinct from planners, writers and both reviewers. Supply the whole
batch, brief, approved plan, decisions, exact change, evidence and history
of failed outcomes, causes and fixes across workers, resets and pushes.
Require evidence and a recommendation for every finding. Block missing,
incomplete or stale assessments.

Automatically delegate only the smallest confirmed, necessary, authorized
first correction within scope. Group other choices with impact and
recommendations. Wait for my decision before assigning optional edits or
expanding scope, even in tests. Delegate the fixes I select.
For new scope, repeated failures or causes, or regressions from earlier
fixes, show me the failure, cumulative growth since the first candidate
and a smaller safe option. Wait for my explicit decision before assigning
edits or starting another review covering that issue. Continue independent
approved work. A required failure still blocks even if I decline a fix.

## Delivery

The machine can reset. When authorized, have writers commit small reviewed
checkpoints. Verify committed content matches both reviews and passing tests
before each approved push. Push promptly to the agreed remote work branch
when eligible, including before long waits. Verify each remote SHA against
the local commit. Never force-push or rewrite published history. Report the
last confirmed remote SHA, local-only progress, blockers and next action.

Follow the approved PR review loop. Use authorized closing references only
for verified, fully addressed issues. For each PR head SHA record checks,
run links, reviewer identities and results, separating required from advisory
evidence. Never infer absent CI from an empty check list. Wait for gating
activity to settle and recheck the head, checks and reviews before mutations.
Assess feedback before fixes, replies or resolutions. Within my approval,
explain declined findings on each thread or in a PR comment linking the
source when there is no thread. Verify replies and resolutions. Keep
unresolved risks open. Repeat all applicable gates on fixes and verify
the pushed fix and tests before marking it fixed.

For review-gated CI, verify early checks, reviews and dispositions.
`reviews_clean` is intermediate. Request full validation only with my
authorization and the acting account's permission. Confirm it started for
this PR head and require the full CI/E2E results. Stale, skipped or missing
required results never count. Recheck the live PR, head, checks, reviewers
and dispositions. Require both local verdicts and full `automation_clean`
with passing evidence for every required case on this exact SHA.
Report the PR link, SHA, evidence and remaining human approvals or blockers.
Stop at human review. Live evaluation, merge, deployment and destructive
cleanup each require separate explicit approval.
```

## Preserve the source and adapt execution

Keep these sections distinct in the export.

- **Source.** Preserve the title, exact revision, original request or ticket
  and clarifications separately from the complete plan. Include decisions,
  exclusions, dependencies, findings, sign-offs and open questions.
- **Target.** Identify each repository, PR base branch and commit, work branch,
  affected paths and prerequisites. Distinguish the planning base from the
  current verified base. Flag drift or unknowns without inventing decisions.
- **Authorization.** Preserve direct user approvals or their absence for
  investigation, design and delivery separately. Include revision, owner,
  actions, limits, stops and deliverables through retries. For each conditional
  decision give the measurement, threshold, authorized action per outcome
  and inconclusive or stop case. Never fill in a missing branch by inference.
- **Plan and evidence.** Include known file operations, owner, precedent,
  callers, tests, coverage matrix, commands and working directories, risks,
  mitigations, success criteria and ordered checkpoints. Flag gaps.
  Inline essential references, actual results and applicable review-loop
  rules, including triggers, required versus advisory checks and reviewers,
  timing, finding dispositions, rechecks and reporting. Dot must be able
  to follow them without the original session or installed skills.

Use repository-relative paths. Separate quoted source from v3 instructions.
Adapt workspace and worker directions throughout, including command blocks.
Label adaptations and keep superseded directions out of executable steps.
Never attribute edited quotes to the user, copy credentials or silently
alter a patch, test or permission. Flag conflicts for resolution.

Trace unavailable checks, including indirect Compose or Testcontainers use,
through existing Actions triggers, conditions, scripts and test selectors.
For equivalent cases, services and assertions, name the approved workflow,
job, trigger, stage and required run link for the exact SHA and cases,
including new tests. Keep other local checks. Report uncertain coverage or
a stage conflict and the decision needed. Never infer a waiver, dispatch,
CI change or publication permission.

## Save and verify

Write one Markdown file at the requested path or default to `dot-handoff.md`
in the current directory. Use an unused filename to avoid overwriting existing
work. Read it back against the source. Verify v3 is the only workflow and
check ownership, gaps, conditional decisions, authority, diffs, evidence
and gates, including embedded commands. Return a link to the file for
copying and stop.
