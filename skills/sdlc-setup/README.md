# Set up your agent

Use `sdlc-setup` to check an existing installation or choose the skills a
workstation, remote agent or bot needs. Setup ends with a readiness report.
It leaves implementation for a separate request.

## Guided setup

With Node.js 22.20+ installed, run this in the account that will use the
skills. Check for custom copies first. Installing a skill with the same name
can overwrite it.

```bash
npx --yes skills@1.8.1 add markhuangai/skills --agent codex --global --copy --yes --skill sdlc-setup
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

List the catalog, then select the skills you want. For example, install
planning alone for Claude Code or the entire catalog for OpenCode.

```bash
npx --yes skills@1.8.1 add markhuangai/skills --list
npx --yes skills@1.8.1 add markhuangai/skills --agent claude-code --copy --yes --skill sdlc-plan
npx --yes skills@1.8.1 add markhuangai/skills --agent opencode --copy --yes --skill '*'
```

The installer does not resolve dependencies. For delivery, select
`sdlc-plan-implementation`, `plan-audit`, `sdlc-verify` and `pr-review-loop`
together. Add `sdlc-plan` if the agent also writes plans.

[Agent instructions](SKILL.md)
