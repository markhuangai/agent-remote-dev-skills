---
name: sdlc-setup
description: Choose, install or check the SDLC skills for a coding CLI, remote agent or bot across repositories. Use for setup, selective installation, dependency checks and delegation preferences.
license: Apache-2.0
---

# SDLC Setup

Configure the agent that will do the work. Setup can run without a target
repository. It ends with a readiness report and never starts a delivery.

## Select the installation

Use the user's request and existing host configuration to resolve the active
CLI, skill source, scope and desired stages. For a shared agent, propose
user-level installation in its persistent home. For an ephemeral bot, give
the same install command for its startup environment. Use project scope for
a single checkout when requested. Ask only about unresolved choices that
affect the install. In unattended mode, report missing decisions.

Combine the selected rows, removing duplicates. A full cycle takes the
planning and delivery rows. Setup itself has no runtime role.

| Goal | Skills | Runtime needs |
| --- | --- | --- |
| Plan | `sdlc-plan` | Specialists and a fresh independent critic for a final plan |
| Export a plan for Dot | `remote-dot-handoff` | An identified source plan for v2 or a finished plan for v1, and a writable destination |
| Deliver a supplied plan through PR review | `sdlc-plan-implementation`, `sdlc-verify`, `pr-review-loop` | Both rows below and the target's test tools |
| Verify plan conformance, outcomes and code quality | `sdlc-verify` | Git and two independent read-only reviewers |
| Review an existing GitHub PR | `pr-review-loop` | Git, authenticated GitHub CLI, Python 3.12+ and one independent assessor per batch |

## Check the agent

Use the active CLI's native subagents and leave model selection to the host.
Verify the harness can start distinct review sessions with history inheritance
disabled and access to the implementing checkout. A tool listing alone cannot prove
launch succeeded. Report untested capabilities separately from verified ones.
The assessor must be separate from both reviewers and the implementer.
Neither review requires another CLI, account login or review workflow by default.

If the user wants an existing external tool, confirm how it starts an isolated
read-only review with the same inputs and receipt. Offer a scoped instruction
in the user's existing agent configuration naming the stage and delegation
method. Apply it only when requested. Merely finding another CLI never selects
it. Do not copy credentials, launch an external reviewer to probe it, or
silently change routes after failure.

Keep branch names, tests, CI jobs and reviewers out of shared settings.
Resolve them from each target's instructions and workflows at task time.
Check only the tools required for the selected stages. Report missing access
or dependencies without changing sign-ins, tool settings or repositories.

## Install and verify

Check the host's skill inventory and both installation scopes for collisions
or shadowed skills. In Codex, count enabled `markhuangai-skills:<name>` entries
toward the matching names above. Avoid installing duplicate copies.

For all skills in a persistent Codex home with automatic updates, use the
[plugin instructions](README.md#codex-plugin). Check the installed plugin
with `codex plugin list --marketplace markhuangai --json`. Verify its release
tag, commit and enabled state. For previews, show the proposed commands
without installing or upgrading anything.

For individual or project copies, use the Agent Skills CLI with Node.js 22.20+.
Honor the user's chosen source, including local checkouts and explicit pins.
Otherwise use the latest stable GitHub release. Resolve the tag with
`gh api repos/markhuangai/skills/releases/latest -q .tag_name` and set
`source="markhuangai/skills@$tag"`. If lookup fails, use a verified release
tag or report the blocker. Never silently fall back to the default branch.
Check availability and dependencies at the selected revision. For older
releases, follow their own delivery skill list. Preserve separately installed
custom auditors and use them only when explicitly selected.

```bash
npx --yes skills@1.8.1 add "$source" --list
npx --yes skills@1.8.1 list --agent "$agent" --json
npx --yes skills@1.8.1 list --agent "$agent" --global --json
```

For a check or preview, report the exact proposed command and stop before
installation. For an authorized install, include only missing names for the
chosen scope and CLI. Preserve custom copies and obtain explicit permission
before replacement. For a release with both reviews in `sdlc-verify`,
install the delivery set on a shared agent with this command.

```bash
npx --yes skills@1.8.1 add "$source" --agent "$agent" --global --copy --yes \
  --skill sdlc-plan-implementation sdlc-verify pr-review-loop
```

Omit `--global` for project scope. Skip installation when all selected packages
already resolve correctly. Recheck discovery, installed paths and dependencies,
including the packaged PR scripts when selected. Distinguish installed files
from skills loaded in the running session. Report the scope, chosen stages,
delegation route, any reload needed and remaining blockers. Setup grants no
authority to commit, push, modify CI or publish a PR.
