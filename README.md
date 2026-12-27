# Mark's Skills

I use these skills to plan changes, check that the code does what I asked for,
and get pull requests ready for human review.

## Quick start

With Node.js 22.20+ installed, run this in your project to add all eight skills
to Codex. Check for custom copies first, since the installer can replace them.

```bash
npx --yes skills@1.8.1 add markhuangai/skills --agent codex --copy --yes --skill '*'
```

To install individual skills, use their names without the folder prefixes.
For example, this picks one skill from each category.

```bash
npx --yes skills@1.8.1 install markhuangai/skills --agent codex --copy --yes --skill sdlc-plan roast-me
```

Then try this in Codex.

```text
$sdlc-plan Help store managers import products from CSV. Plan the change and stop before implementation.
```

For Claude Code, OpenCode, shared agents or individual installs, see the
[setup guide](skills/sdlc/sdlc-setup/README.md).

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
