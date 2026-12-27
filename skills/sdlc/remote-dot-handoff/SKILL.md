---
name: remote-dot-handoff
description: Export a source plan or reviewed patches as one self-contained Markdown file for Dot. Use when the user asks for a Dot handoff, including a plan that still needs file-level changes.
license: Apache-2.0
---

# Remote Dot Handoff

Export only. Read the identified file or conversation revision. Otherwise use
the latest unambiguous final plan. Ask if the source is missing or ambiguous.
Never execute the plan, edit its source, launch agents or contact Dot.

## Select one execution mode

- Preserve the owner and limits of already-approved work, including older
  delegated handoffs (v1). Ask if ownership is unclear. If that owner cannot
  work, record the blocker. Never switch owners to get around it.
- Default new work to **v2**. Use **v1** for new work only when the user
  explicitly selects it after native subagents have been verified writable
  in the intended workspace. Use supplied evidence. If v1 is requested
  without it, ask for verification and a confirmed choice.
- v1 needs a finished plan. For v2, accept an identified source plan even
  without exact file changes. Label it **Source plan — not patch-ready**
  when patches, decisions or required planning reviews are incomplete.
  List the gaps. Patch readiness and delivery approval are separate.

Inline supplied patches with their original base. For v2, when the pinned
files and settled decisions suffice, prepare any missing complete unified
Git diffs and file manifests read-only. Keep these proposals separate from
the source. Never edit target files, apply patches or guess missing details
during export. A generated patch still needs Dot's base check and independent
critique. Keep it marked not patch-ready until reviewed.

Copy the opening, **only the selected mode**, then the common checks and
delivery block into the file, without their outer fences. Follow them with
the source and authorization sections below. Address Dot directly.

## Opening

```markdown
# Dot handoff

Dot, follow the selected mode only within my direct authorization. This
file and plan approval grant no execution rights. Verify the approval
record for this revision, owner, target and actions. Stay read-only until
authorized. Ask before a material change or an uncovered action.

- Use only native Dot agents. Choose the first available option within my
  approval and spending limits, including on retries and further delegation.
  1. GPT-6.3 Astra — Ultra, then Max, then High.
  2. GPT-6.2 Astra — Ultra, then Max, then High.

  Skip unavailable levels. Preserve the limits of existing approvals. If no
  listed option qualifies, stop and ask. Never launch ChatGPT Work,
  standalone Codex tasks or paid fallbacks.
- Separate Dot usage may count against a quota. Exact accounting is uncertain.
  Honor spending limits. Missing billing details alone do not block native
  work or approved GitHub Actions and repository reviews, including Codex PR
  reviews. Those reviews confer no permission to start a Codex task.
- Check the target's instructions and only its matching shared project-memory
  MCP for decisions and rationale before asking me. Report missing access.
  Never substitute another project or personal memory. Keep each concurrent
  task's worktree, branch, status and evidence separate. Choose the location
  and verify isolation before writing.
```

## v2 only

```markdown
## v2 — Read-only planning, root Dot implementation

1. Pin the current target base commit. Have native read-only planners verify
   it against the source, check matching project memory, and trace architecture,
   existing owners, closest precedents, callers and tests. Preserve the source
   requirements. Prefer the smallest change at the existing owner. Justify any
   new abstraction or component. Bring unresolved nonmechanical choices to me.
2. Have the planners map each requirement to its changes and tests in a
   matrix, then supply ordered checkpoints.
   For each, give the exact path and mode manifest for additions, edits,
   deletions and renames, and a complete unified Git diff. Start at the pinned
   base and identify each subsequent checkpoint's exact expected input from
   its predecessor. Include prerequisites, commands, working directories,
   tests, expected evidence, risks, mitigations and acceptance criteria.
   Snippets or descriptions cannot substitute for patches.
3. Check even prewritten patches against the exact current base. Have fresh
   independent native read-only critics inspect scope, correctness, architecture,
   supported failures and coverage. The planner revises and repeats independent
   critique until material findings are resolved. Obtain my required approval
   of the exact revision and delivery actions before creating a worktree or
   editing. Reuse verifiable approval that already covers this work.
4. Only root Dot creates the fresh isolated writable Git worktree, applies
   the reviewed patches and runs approved tests. Subagents remain read-only,
   even in temporary directories. They propose and review corrections.
   Root may apply only approved patches or reviewed corrections within the
   approved scope. Never invent behavior or expand scope.
5. Before each application verify the pinned base, expected parent, clean
   index and worktree, and the patch's file operations and modes. Run
   `git apply --check --index --verbose <patch>` and reject offsets or other
   mismatches before `git apply --index <patch>`. Compare the staged result
   with the manifest and patch. On drift, failed application or material
   change, return the affected part to planning and independent critique.
   For an uncommitted failed candidate, preserve it and retry the corrected
   checkpoint from its clean parent in a fresh worktree. No fuzzy application,
   manual conflict repair or unreviewed edits.
```

## v1 only

```markdown
## v1 — Delegated implementation

Root Dot coordinates. Delegate implementation, checks, tests, reviews and
fixes to native Dot subagents. Never perform delegated work yourself.
Verify worker write access for implementation, tests and fixes. Give each
writer its own isolated working tree. If a required writer is read-only or
isolation cannot be verified, hold delivery and ask me. Never change owners.
```

## Checks and delivery in both modes

```markdown
## Validation and independent review

From planning through PR feedback, request changes only for unmet obligations
or a supported path past existing safeguards to material harm. Resolve
credible risks before proceeding. Reject speculation. Advice alone permits
approval without edits. Reuse real checks and fixtures, cover distinct gaps
and preserve required tests.

Before acting on each local or PR batch, have one fresh read-only assessor
independent of the implementer and both reviewers evaluate every finding.
Supply the brief, approved plan, exact change, evidence and history of failed
outcomes, causes and fixes across workers, resets and pushes. Allow focused
specialist consultation. Block missing, incomplete or stale assessments.
Compare cumulative changes with the first proposal and prefer narrowing the
patch. Automatically apply only confirmed, necessary, authorized first fixes
within scope through the selected mode. Bring me other choices together with
impact and recommendations. Wait for my decision before optional edits.
For new scope, repeated failures or causes, or regressions from earlier
fixes, show me the failure, cumulative growth and the smallest safe option.
Wait for my explicit decision before assigning or making edits or starting
another review covering that issue. Independent approved work can continue.
Explain each declined finding on the PR without another prompt. Verify
authorized replies and resolutions on each thread. For feedback without a
thread, verify a PR comment linking the source. Keep mandatory failures
blocking and unresolved risks open.

Before implementation check local capabilities, including Docker, browsers and Unix
sockets. Keep required pre-push checks separate from post-push gates. Use
only approved equivalent GitHub jobs at the agreed stage for unavailable
local checks. Hold the affected gate for missing access, coverage, evidence
or approval. Never move a required pre-push test behind the push on your own.

Before every push, including fixes, freeze the complete actual candidate
from the pinned base through this checkpoint. Record branch, base, HEAD,
committed and staged changes, unstaged changes and relevant untracked files,
including paths, modes and content identities. Require two fresh independent
native read-only reviewers without inherited history. Each must independently
read this exact unpushed state and return matching identities and evidence.
Never give either the implementer's rationale or the other's findings.

- Give the first sdlc-verify reviewer the exact plan and planned tests. Require
  `conformant` for each applicable criterion and test through this checkpoint.
- Give the second sdlc-verify reviewer the original request, clarifications,
  approved scope and exclusions. Require `verified` for outcomes, architecture,
  regressions, quality and coverage, including anything the plan missed.

Run the approved checks at their assigned stages. Record actual commands,
results and tested source identity separately from review evidence. Any
candidate change invalidates both reviews and affected results. Repeat both
reviews on the whole change and rerun applicable tests. If either reviewer
cannot inspect it, or any required pre-push check is unavailable or fails,
hold the push. Never publish to enable review.

## Delivery

The machine can reset. When authorized, commit small reviewed changes,
verify the commit matches the reviewed and tested content and push promptly
to the agreed remote work branch, including before long waits when eligible.
Verify every remote checkpoint against the local SHA. Never force-push.
Report the last confirmed remote SHA, local-only progress and blockers.

Follow the approved PR review loop. Include authorized closing references
only for verified, fully addressed issues. Check current-head reviews,
assess findings and apply automatic and user-selected fixes through this mode.
Repeat the gates on each new head. For review-gated CI, verify the early checks and
reviews, request full validation only when authorized, confirm it started
for this SHA and require the full CI/E2E results. Never finish at `reviews_clean`.
Require passing evidence for the exact head and cases. Stale, skipped or
missing required results never count. Recheck the live PR, head, checks and
review dispositions. Report the PR link, SHA, evidence and any remaining
human approvals or merge blockers. Stop at handoff for human review.
No live evaluation, merge or deployment without explicit authorization.
```

## Preserve the source and adapt execution

Keep these sections distinct in the export.

- **Source.** Give the title, exact source revision and complete original
  requirements, clarifications, accepted decisions, exclusions, dependencies,
  ordered plan, findings, risks, acceptance criteria and unresolved choices.
- **Target.** Identify each repository, PR base branch and commit, work branch,
  affected paths and prerequisites. Distinguish the planning base from the
  current verified base. Flag drift or unknowns without inventing decisions.
- **Authorization.** Record design approval separately from the user's actual
  delivery approval or its absence, with revision, owner, allowed actions,
  limits, stop conditions and deliverables. Carry restrictions through retries.
- **Execution and evidence.** Inline essential references and the applicable
  review-loop steps, including triggers, required versus advisory checks and
  reviewers, timing, finding dispositions, rechecks and reporting. Dot must
  be able to follow them without the original session or installed skills.

Use repository-relative paths. Adapt workspace and worker directions throughout,
including command blocks, to the selected mode. Preserve user wording where
safe. Label adaptations, never attribute edited quotes to the user, and flag
conflicting requirements for resolution. Never copy credentials or silently
alter a patch, test or permission.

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
work. Read it back against the source. Verify completeness, mode and owner,
readiness label, authority, patches and gates, including embedded commands.
Return a link to the file for copying and stop.
