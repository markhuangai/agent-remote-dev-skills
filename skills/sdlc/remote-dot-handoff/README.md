# Hand a plan to Dot

Use `remote-dot-handoff` to take a plan from a file or conversation into
Dot SDLC v3. Give it the source revision and a writable destination. It
writes one self-contained Markdown file, defaulting to `dot-handoff.md`.
It never edits the project, starts agents, contacts Dot or grants permission.

```text
$remote-dot-handoff Export revision 3 of plans/import.md to import-handoff.md. Keep the existing approval limits and parser memory rule.
$remote-dot-handoff Export our CSV import outline. We haven't chosen the files yet. Dot may finish planning only.
```

Copy the entire file into Dot. It carries the original request, plan,
decisions, target repository, base and work branch, checks, evidence and
approval limits. An **Incomplete source plan** lists the gaps. Native
planners finish the file-level work and independent critics check the plan
before implementation. Supplied diffs are preserved. You can start without one.

## What happens in Dot

Root Dot coordinates native subagents for planning, implementation, tests,
QA, fixes and independent review. Each writer needs its own writable,
isolated worktree. If a writer has read-only access or a reviewer cannot
see a new file, Dot reports the blocker and holds that step. Work already
in flight keeps its approved owner and limits. A conflict with v3 comes
back to you before the handoff proceeds.

For example, suppose you approved reusing the CSV parser if peak memory
on the agreed import is at most 256 MiB, with a stop for any other result.
At 220 MiB, Dot reports the measurement and proceeds within that approval.
At 280 MiB or with an inconclusive reading, it pauses the parser change.
If you approved only the measurement, Dot reports it and stops either way.

Two reviewers inspect the same unpushed change. Only a batch with findings
needs a separate assessor. Clean reviews still need passing required checks,
including any review-gated CI/E2E for the exact PR head, before human review.

Dot skips unavailable models in the [native priority order](SKILL.md#instructions-for-dot)
and asks if none qualifies. Usage may count against your quota. Exact
billing is uncertain. Approved repository CI and PR reviews give no
permission to launch standalone Codex tasks.
