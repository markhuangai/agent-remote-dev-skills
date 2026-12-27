# Contributing

Each skill lives in `skills/<category>/<name>/` and can be installed separately.
Use `sdlc` for development workflows and `meme` for humor. Keep skill names
unique across categories because the installer uses the name alone.

- Write a short `README.md` for people. Show when to use the skill, a realistic
  request, what it needs and what the user should expect.
- Put agent instructions in `SKILL.md`. Set the YAML `name` to the directory
  name and use `description` to explain when the skill applies.
- Keep supporting files inside the skill. Link detailed procedures from
  `SKILL.md` and document any dependencies on other skills or tools.
- When adding a skill, link its guide from the [catalog](README.md#choose-a-skill)
  and include it in the [installation checks](scripts/smoke_install.py).

## Check your changes

From the repository root, use Python 3.12+ and Node.js 22.20+.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python scripts/validate_skills.py
.venv/bin/python -m unittest discover -s scripts -p 'test_*.py'
.venv/bin/python -m unittest discover -s skills/sdlc/pr-review-loop/scripts -p 'test_*.py'
.venv/bin/python scripts/smoke_install.py
```

The [validation workflow](.github/workflows/validate-skills.yml) runs the same
checks. The smoke test uses `skills@1.8.1` to install the catalog, individual
skills, a selection from both categories and the delivery set into temporary
Codex, Claude Code and OpenCode projects. It checks the installed files
against the originals.

The planner uses `disable-model-invocation` for Claude Code and OpenCode v2.
The generic `skill-creator` quick validator rejects this field. Use the
repository validator and installation checks above to verify the package.

For instruction changes, exercise a realistic task and a relevant failure
case, such as a missing dependency or a review of an outdated commit. Include
the observed behavior in your PR.
