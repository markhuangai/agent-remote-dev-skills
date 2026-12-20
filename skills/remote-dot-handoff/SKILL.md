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

- Delegate implementation, checks, reviews and fixes through Dot's own
  subagents. Use only GPT-6.3 Astra or GPT-6.2 Astra with max or high reasoning.
- Before starting, verify from Dot's routing and billing settings that no
  part of this work will use my Codex or ChatGPT subscription. A model name
  alone cannot establish this. Apply the same limits to retries and further
  delegation. If you cannot verify or use an allowed route, stop and ask me.
  Never fall back to Codex, ChatGPT or doing the delegated work yourself.
- Choose how and where to set up the work. Give each worker a dedicated,
  isolated working tree. Never share an active working directory. If you
  cannot verify isolation before work begins, stop and ask me.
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

Inline essential context from the conversation and local references.
Explain the steps required by referenced skills so Dot can follow the
plan without those skills installed. Never copy credentials or invent
missing decisions.

## Save and verify

Write one Markdown file at the requested path or default to `dot-handoff.md`
in the current directory. Use an unused filename to avoid overwriting existing
work. Read it back against the source. Check that Dot can follow it without
the planning session and that no conflicting execution instructions remain.
Return a link to the file for copying and stop.
