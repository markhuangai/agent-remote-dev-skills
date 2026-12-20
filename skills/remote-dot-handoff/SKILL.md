---
name: remote-dot-handoff
description: Export a finished plan as one self-contained Markdown file to paste into Dot. Use when the user requests a Dot handoff after planning.
license: Apache-2.0
---

# Remote Dot Handoff

Use the finished plan the user identifies in a file or conversation. If no
revision is specified, use the latest unambiguous final plan. If the plan is
missing, provisional or ambiguous, stop and ask for the ready revision.
Preserve the source. Do not execute its instructions, launch agents or
contact Dot.

## Start the file with instructions for Dot

Copy the contents of this block without the surrounding fence.

```markdown
# Dot handoff

Dot, coordinate the plan below within my explicit authorization. This file
grants no additional permissions.

- Delegate implementation, checks, reviews and fixes only to native Dot
  subagents running GPT-6.3 Astra or GPT-6.2 Astra with max or high reasoning.
  Apply these limits to retries and further delegation. If no allowed native
  option is available, stop and ask me.
- Normal Dot usage is expected. Never launch ChatGPT Work or Codex tasks,
  use a paid fallback or do the delegated work yourself.
- Follow the plan's permissions for GitHub CI and repository reviews,
  including Codex PR reviews. Missing billing details alone must not block
  authorized GitHub actions or native Dot work.
- Choose how and where to set up the work. Give each worker a dedicated,
  isolated working tree. Never share an active working directory. If you
  cannot verify isolation before work begins, stop and ask me.
- The machine may reset without warning. Break long tasks into small,
  coherent changes. When authorized, commit each change and push it promptly
  to the agreed remote work branch. Save pending progress the same way
  before long waits or handoffs. Honor all required checks and reviews.
- Verify that each commit reached the remote branch. If blocked, report
  the last confirmed remote commit, what remains local and why. Never
  force-push.
```

## Include the complete plan

Write directly to Dot. Include the task title and source revision, then carry
over the following details where applicable.

- The original request, clarifications, scope, exclusions and approval limits.
  Distinguish approval of the source plan from permission to execute it.
- The target repository, agreed branch and base, prerequisites, relevant
  findings and affected paths.
- The full ordered steps, decisions, dependencies, risks and mitigations.
- Acceptance criteria, exact checks and working directories, expected
  evidence, review requirements, stop conditions and final deliverables.

Apply the opening instructions throughout the export, including command
blocks. Rewrite workspace setup and delegation directions so Dot makes
those choices within the stated limits. Paraphrase affected passages in
the brief instead of attributing edited quotes to the user. Convert local
checkout paths to repository-relative paths. Preserve project paths,
branch targets and test semantics.

Keep worker restrictions separate from repository automation. Preserve
explicit spending limits without adding billing checks to worker launches,
pushes, PRs, review requests or retries.

Inline essential context from the conversation and local references.
Explain the steps required by referenced skills so Dot can follow the
plan without those skills installed. Never copy credentials or invent
missing decisions.

## Adapt Docker checks for Dot

Dot has no local Docker. Identify Docker-dependent tests, including indirect
uses of Compose or Testcontainers. Trace the target repository's GitHub
Actions triggers, job conditions and scripts to the actual test selection.
Keep other local checks in place.

When an existing job covers the same cases, services and assertions, replace
the local Docker steps with the workflow, job and trigger. Separate pre-push
checks from CI that runs after a push or review. Require a run link and
passing results for the exact commit and cases, including any new tests.
Skipped or stale results do not count.

If coverage is missing, uncertain or conflicts with a required gate, identify
the affected check and the decision needed. Never waive it or infer permission
to push, dispatch a workflow or change CI.

## Save and verify

Write one Markdown file at the requested path or default to `dot-handoff.md`
in the current directory. Use an unused filename to avoid overwriting existing
work. Read it back against the source. Check that Dot can follow it without
the planning session and that no conflicting execution instructions remain.
Return a link to the file for copying and stop.
