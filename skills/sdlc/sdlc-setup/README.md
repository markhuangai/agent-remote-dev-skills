# Set up your agent

Use `sdlc-setup` to check an existing installation or choose the skills a
workstation, remote agent or bot needs. Setup ends with a readiness report.
It leaves implementation for a separate request.

## Codex plugin

For the full catalog across projects, install the plugin once in the
account that runs Codex. Check for existing copies or symlinks first.
Installing both ways can leave two versions of a skill available.

```bash
codex plugin marketplace add markhuangai/skills
codex plugin add markhuangai-skills@markhuangai
codex plugin list --marketplace markhuangai --json
```

Look for `markhuangai-skills@markhuangai` under `installed` with `enabled`
set to `true`. The source includes the release tag and commit. Codex checks
for a new marketplace pin at startup. To refresh immediately, run
`codex plugin marketplace upgrade markhuangai` and start a new session.

Plugin skills use the prefix `$markhuangai-skills:`. Try this in Codex.

```text
$markhuangai-skills:sdlc-setup Preview what this shared bot needs to deliver approved plans through PR review.
```

## Guided setup with individual copies

To install only the setup skill, use Node.js 22.20+ and an authenticated
GitHub CLI (`gh`). The Bash commands below resolve the latest stable release.
Without `gh`, copy the tag from the [latest release](https://github.com/markhuangai/skills/releases/latest)
and set `tag` by hand. Check for custom copies first. Installing a skill
with the same name can overwrite it.

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" --agent codex --global --copy --yes --skill sdlc-setup
```

Omit `--global` to install in the current project. For Claude Code or
OpenCode, replace `codex` with `claude-code` or `opencode`. The
[Agent Skills CLI](https://github.com/vercel-labs/skills) lists other
supported agents.

Once your agent can see the skill, try one of these requests.

```text
$sdlc-setup Preview what this shared bot needs to deliver approved plans through PR review.
$sdlc-setup Install planning and delivery for this project.
```

A preview shows the proposed command without installing anything. Setup
checks existing skills, tools and support for independent review sessions.
For a disposable runner, use the approved command in its startup script.

## Install directly

List the available skills first.

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" --list
```

In the same shell, choose the install command for your agent. These
examples install planning alone for Claude Code or all skills for OpenCode.

```bash
npx --yes skills@1.8.1 add "markhuangai/skills@${tag:?Set the release tag first}" --agent claude-code --copy --yes --skill sdlc-plan
npx --yes skills@1.8.1 add "markhuangai/skills@${tag:?Set the release tag first}" --agent opencode --copy --yes --skill '*'
```

Manual installs stay on the selected tag. To upgrade, look up the latest
tag again and rerun your install command with the same scope and skills.

The installer does not resolve dependencies. For delivery, select
`sdlc-plan-implementation`, `sdlc-verify` and `pr-review-loop` together.
For a standalone PR, `pr-review-loop` is enough. Add `sdlc-plan` if the agent
also writes plans.

The standalone `plan-audit` package from v1.0.0 and v1.0.1 is now part of
`sdlc-verify`. Use the dependency list for your selected release. An existing
custom auditor can still handle the plan review when you explicitly select it.

[Agent instructions](SKILL.md)
