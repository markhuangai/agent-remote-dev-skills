# Mark's Skills

I use these skills to plan changes, check that the code does what I asked for,
and get pull requests ready for human review.

## Quick start

### Codex with automatic updates

Run these commands once to use all eight skills across Codex projects.
If you already have manual copies or symlinks, choose one install method
to avoid duplicate skills.

```bash
codex plugin marketplace add markhuangai/skills
codex plugin add markhuangai-skills@markhuangai
```

Start a new Codex session and try this.

```text
$markhuangai-skills:sdlc-plan Help store managers import products from CSV. Plan the change and stop before implementation.
```

Codex checks the [marketplace](.agents/plugins/marketplace.json) at startup.
You get the next stable release when the maintainer updates the pinned
commit. Unreleased changes on `main` stay out of your installation.
When following the guides below, prefix skill names with `$markhuangai-skills:`.

### Install the latest stable release in a project

Choose your CLI and paste its entire block into Bash in your project.
Each block installs all eight skills using Node.js 22.20+ and an authenticated
GitHub CLI (`gh`). Back up custom copies first. Claude Code uses
`.claude/skills/`. The other CLIs below share `.agents/skills/`, so you
only need to install there once per project.

<details open>
<summary><strong>Claude Code</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent claude-code --copy --yes --skill '*'
```

</details>

<details>
<summary><strong>Antigravity CLI (AGY)</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent antigravity-cli --copy --yes --skill '*'
```

</details>

<details>
<summary><strong>Codex CLI (manual project copies)</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent codex --copy --yes --skill '*'
```

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent gemini-cli --copy --yes --skill '*'
```

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent github-copilot --copy --yes --skill '*'
```

</details>

<details>
<summary><strong>OpenCode</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent opencode --copy --yes --skill '*'
```

</details>

<details>
<summary><strong>Cursor CLI</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent cursor --copy --yes --skill '*'
```

</details>

<details>
<summary><strong>Pi</strong></summary>

```bash
tag=$(gh api repos/markhuangai/skills/releases/latest -q .tag_name) &&
  npx --yes skills@1.8.1 add "markhuangai/skills@$tag" \
    --agent pi --copy --yes --skill '*'
```

</details>

**To upgrade**, rerun your block. It resolves GitHub's latest stable tag
each time. Manual copies stay on the selected tag with `skills update`.
The version in `skills@1.8.1` selects the installer.

To pick individual skills, replace `--skill '*'` with `--skill sdlc-plan roast-me`.
Manual Codex copies use short names like `$sdlc-plan`. Without `gh`, use the
tagged command on the [latest release](https://github.com/markhuangai/skills/releases/latest).
See the [setup guide](skills/sdlc/sdlc-setup/README.md) for shared agents,
plugin verification and other install options.

## Choose a skill

| I want to… | Guide |
| --- | --- |
| Choose and install skills for my agent | [sdlc-setup](skills/sdlc/sdlc-setup/README.md) |
| Turn an idea or ticket into a reviewed plan | [sdlc-plan](skills/sdlc/sdlc-plan/README.md) |
| Export a plan for Dot | [remote-dot-handoff](skills/sdlc/remote-dot-handoff/README.md) |
| Take an approved plan through implementation, tests and PR review | [sdlc-plan-implementation](skills/sdlc/sdlc-plan-implementation/README.md) |
| Check the implementation against the exact plan | [plan-audit](skills/sdlc/plan-audit/README.md) |
| Check the original request and look for regressions | [sdlc-verify](skills/sdlc/sdlc-verify/README.md) |
| Resolve feedback and check CI on an open PR | [pr-review-loop](skills/sdlc/pr-review-loop/README.md) |
| Get a personal roast based on my chats | [roast-me](skills/meme/roast-me/README.md) |

[Contributing](CONTRIBUTING.md) · [Apache 2.0 license](LICENSE)
