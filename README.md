# Agent Remote Dev Skills

Run an SDLC workflow in one coding CLI on a workstation, remote agent or bot.
Install the skills once for a shared agent. Each task uses the target repository's
instructions, branch policy, test commands and review requirements.

Start with an idea, ticket or existing plan. Review the proposed change and
delivery steps, then authorize delivery once. Two independent reviewers check
the implementation before publication. The agent handles tests, GitHub PR
creation, CI and review fixes, then stops when the PR is ready for human review.

## Install

Use the [Agent Skills CLI](https://github.com/vercel-labs/skills) with Node.js
22.20 or later. Existing skills with the same names may be replaced. Inspect
custom copies before installing.

For guided setup, install only `sdlc-setup` in the agent's user account. Replace
`codex` with the installer ID for your CLI. Omit `--global` for project scope.

```bash
npx --yes skills@1.8.1 add markhuangai/agent-remote-dev-skills --agent codex --global --copy --yes --skill sdlc-setup
```

In a session that can see the new skill, ask for the stages your agent needs.

```text
$sdlc-setup Preview a shared bot installation for delivering supplied plans through PR review.
$sdlc-setup Install planning and delivery for this agent across repositories.
```

Setup checks existing installations and selects dependencies for the requested
stages. For a disposable runner, use its proposed command during startup. Setup
is optional. To install the complete catalog directly into one project, run

```bash
npx skills add markhuangai/agent-remote-dev-skills --skill '*' -a codex -y
```

Choose another supported agent or install globally:

```bash
npx skills add markhuangai/agent-remote-dev-skills --skill '*' -a claude-code -y
npx skills add markhuangai/agent-remote-dev-skills --skill '*' -a opencode -y
npx skills add markhuangai/agent-remote-dev-skills --skill '*' -a codex -g -y
```

List the catalog without installing, or install a standalone module:

```bash
npx skills add markhuangai/agent-remote-dev-skills --list
npx skills add markhuangai/agent-remote-dev-skills --skill sdlc-plan -a codex -y
npx skills add markhuangai/agent-remote-dev-skills --skill sdlc-verify -a codex -y
npx skills add markhuangai/agent-remote-dev-skills --skill pr-review-loop -a codex -y
```

Installation uses `SKILL.md` packages. See the installer's
[supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
for other CLIs. Host permissions, skill invocation syntax, and independent-agent
capabilities vary. A supported install target does not guarantee every workflow
capability.

## Skills

| Skill | Purpose | Dependencies |
| --- | --- | --- |
| [sdlc-setup](skills/sdlc-setup/SKILL.md) | Check an agent and install selected stages for one or many repositories. | Agent Skills CLI for installation. |
| [sdlc-plan](skills/sdlc-plan/SKILL.md) | Agree on scope, experiments, tests and delivery for an idea or ticket. | Specialists and a fresh independent critic. |
| [remote-dot-handoff](skills/remote-dot-handoff/SKILL.md) | Export a source plan or reviewed patches as one Markdown file for Dot. | An identified plan and a writable destination. |
| [sdlc-plan-implementation](skills/sdlc-plan-implementation/SKILL.md) | Deliver an authorized plan through a tested PR. | All three modules below and the repository's test tools. |
| [plan-audit](skills/plan-audit/SKILL.md) | Check implementation and planned tests against the exact plan. | Git and a fresh read-only subagent. |
| [sdlc-verify](skills/sdlc-verify/SKILL.md) | Check original user outcomes, regressions and code quality against repository evidence. | Git and a separate fresh read-only subagent. |
| [pr-review-loop](skills/pr-review-loop/SKILL.md) | Validate findings, fix blockers, and monitor current-head checks and reviews. | Git, GitHub CLI, Python 3.12+. |

For a bot that receives plans, install the four delivery skills together.
The installer does not resolve dependencies automatically. Add `sdlc-plan`
for the full cycle. Each reviewer can also be installed independently.

```bash
npx --yes skills@1.8.1 add markhuangai/agent-remote-dev-skills --agent codex --copy --yes \
  --skill sdlc-plan-implementation plan-audit sdlc-verify pr-review-loop
```

For standard delivery, the active CLI chooses the models and starts two fresh
read-only sessions per round. No extra subscription, API key or review workflow
is required. Host usage limits still apply. A user-selected `plan-audit` can
specify its own launcher and require the auditor to resume its own session for
the same plan and base. Both reviewers inspect the full current change
independently, and `sdlc-verify` always starts fresh. Missing reviewers block
delivery.

## Use

### Plan a change

Invoke `sdlc-plan` explicitly in the target project. Either a plain request or a
linked issue can start the workflow. For example, in Codex:

```text
$sdlc-plan I want to let store managers import products. Help me decide what to prove first and how to test it.
$sdlc-plan Plan a dry-run mode for the import command. Stop after planning.
$sdlc-plan Plan https://github.com/OWNER/REPO/issues/123 through a PR targeting release/2.x. Wait for my delivery approval.
```

Use `/sdlc-plan` in Claude Code or `@sdlc-plan` in OpenCode v2. If the host
lacks an invocation control for skills, explicitly ask it to use `sdlc-plan`.
The planner preserves the original request and clarifications. It traces the
affected components, work branch, PR base, dependencies, checks and reviewer
policy. Each requested outcome gets a check, location, stage and expected
evidence. For example, a desktop packaging change may require a platform build
in CI while an API change in the same repository needs local integration tests.

For a proof of concept, decide what to learn and what result would justify
continuing. In an existing project, the planner follows your architecture and
test procedures and flags coverage gaps for your decision. In a new project,
agree on shared standards for diagnostics, testing, evaluation and release
readiness before drafting feature tickets.

The planner checks previous attempts and working examples. It asks directly
for missing facts or permission. Each open choice gets a ranked table of
3–4 options when viable, including benefits, drawbacks and cost. It groups
related questions and waits for your answers before drafting affected work.

Each ticket covers one topic, from implementation through verification.
An import ticket might include a fresh agent using a sandbox storefront
without a walkthrough. A separate check confirms the products and prices
persisted. During authorized delivery, required fixes go back to the
implementer with the run ID and diagnostic evidence. The corrected build
must pass a clean rerun. Planning alone does not launch the app or file issues.

A fresh critic challenges the ranking, coverage and scope. Advice can accompany
approval. Every participant must agree to the same revision. Edits reopen
review. Open decisions or missing reviews leave a provisional plan.

Keep the final plan in chat, save it as local Markdown files or publish GitHub
issues. The planner offers the choice if you haven't specified it. For work
spanning multiple PRs, it previews the tickets and their dependencies together.
You approve the destination and contents before it writes files or opens issues.
Publishing tickets does not start implementation.

For planning alone, stop at the plan. For delivery, approve the exact final
revision and the stated actions in one message. For example, “I approve
revision 2 for delivery through a PR ready for human review, including the
listed commits, pushes and review fixes.” The planner then hands off directly
to `sdlc-plan-implementation`. Design approval alone does not authorize delivery.

Claude Code and OpenCode v2 use the host-specific `disable-model-invocation`
field. The `skill-creator` quick validator rejects that field. This repository
validates the CLI package with its own validator and installation smoke test.

### Hand off a plan to Dot

Identify a plan in the conversation or in a file.

```text
$remote-dot-handoff Export our source plan for Dot to finish planning. Delivery is not approved.
$remote-dot-handoff Prepare docs/approved-plan.md for Dot and save it as import-handoff.md.
```

Copy the entire generated file into Dot. The exporter defaults to
`dot-handoff.md`, preserves the source revision and approval limits, and
stops without contacting Dot. Exporting a plan grants no delivery authority.

New handoffs default to **v2** because native Dot subagents currently have
read-only workspaces. A plan without complete patches is marked **not
patch-ready**. Read-only planners and independent critics prepare and review
complete diffs against a pinned base. After approval, only root Dot applies
the reviewed patches and runs tests in a fresh isolated worktree.

**v1** keeps implementation, testing and fixes with native workers. For new
work, select it explicitly after verifying worker write access. Existing
approvals keep their original owner. If that owner cannot proceed, Dot stops.

In both modes, two fresh independent reviewers must see the exact unpushed
change. After required checks and reviews, Dot can promptly push small
authorized commits to the work branch and verify each checkpoint to limit
loss from machine resets. The full PR review and CI gates still apply.

The handoff uses only native Dot agents. It considers GPT-6.3 Astra before
GPT-6.2 Astra. For each model, it selects the first available reasoning level
your approval and spending limits allow, starting with Ultra, then Max, then
High. If no option qualifies, Dot stops and asks.

The handoff rules out ChatGPT Work, standalone Codex tasks and paid fallbacks.
Normal Dot usage may count toward your quota. Missing billing details do not
block authorized work. GitHub CI and repository reviews follow the plan's own
permissions.

Dot checks local capabilities such as Docker, browsers and Unix sockets.
Only approved jobs with equivalent coverage can cover unavailable checks.
Required pre-push checks stay in place unless a change is approved. After
publication, Dot verifies the required GitHub results for the exact PR head.

### Deliver an agreed plan

Start your coding CLI in the target repository with Git, authenticated GitHub CLI
access, Python 3.12+, the project's test tools, and permission to publish a branch
and PR. The host must support separate read-only review sessions.

Use your CLI's native skill invocation, or explicitly ask it to load the named
skill. For example, in Codex:

```text
$sdlc-plan-implementation I approve delivery of revision 2 in docs/approved-plan.md for issue #123.
Start now, including the listed edits, commits, pushes, PR creation, CI and review fixes.
```

In Claude Code:

```text
/sdlc-plan-implementation I approve revision 2 in docs/approved-plan.md for issue #123
and its listed delivery steps through a PR ready for human review. Start now.
```

You can also provide the request and plan inline or identify them in the
conversation. A ticket is optional. If a supplied plan is the entire request,
say so. When a separate brief exists, the verifier needs its original text
and scope decisions to catch omissions in the plan.

Delivery uses the same decision rules as planning. A routine fix can proceed
when the evidence settles it within scope. If a preference is unclear, even
on a minor point raised in review, the implementer checks prior decisions
and brings the remaining choice back to you.

The [review guide](skills/sdlc-plan-implementation/references/review-fixes.md)
distinguishes required fixes from advice, unsupported claims and unresolved
risks. When fixes accumulate, the agent compares product code, tests and
other changes with the first candidate and checks for a smaller remedy.

Delivery runs the agreed QA at the chosen stage. When the plan calls for a
fresh agent, it operates the real interface in an isolated environment.
The coordinator verifies the resulting state and links failures to the build
and diagnostic evidence. A blocked required run prevents handoff. Report
advisory observations separately. Later release checks stay with their named
owner.

For standalone reviews, use the relevant skill directly.

```text
Use plan-audit with the supplied plan, this repository, and base commit <SHA>.
Use sdlc-verify to check the implementation against the original request above and base commit <SHA>.
Use pr-review-loop on PR <number> to fix in-scope blockers and verify configured gates.
```

## Execution and handoff

```mermaid
flowchart TD
    A[Approved brief and plan] -->|Preflight passes| B[Implement or fix]
    B --> C[Plan audit]
    C -->|Plan gap| B
    C -->|Conformant| D[Verify requested outcomes and quality]
    D -->|Required fix| B
    D -->|Verified| E[Run local tests and agreed pre-PR QA]
    E -->|Fix required| B
    E -->|Pass| F[Publish or update PR]
    F --> G[Verify CI, PR-stage QA and feedback]
    G -->|Required fix| B
    G -->|Latest commit passes| H[Stop for human review]
```

Preflight validates the plan against actual code, applicable instructions,
workspace state, dependencies, permissions, and the repository's validation
policy. It resolves routine details from verified evidence. Ambiguous scope,
a material contradiction, unsafe overlapping changes, a missing module,
an unavailable reviewer or an unusable required check blocks affected work
with a specific next action.

Honor the agreed work branch and PR base. Otherwise determine the base from
repository policy or the verified default branch. Read applicable instructions
such as `AGENTS.md` and `CLAUDE.md`, test scripts, workflows and repository
rules for every task. No reviewer is
required or exempted by product name.

**Local** means the checkout on the machine doing the implementation, including
a remote agent server. Run all pre-PR tests there. After the PR opens, verify
CI remotely. For example, run unit tests in the agent checkout and let PR
CI run its configured end-to-end suite. When CI lacks that suite, run it
locally before opening the PR if repository policy permits.

If no remote checks apply, the [review loop](skills/pr-review-loop/references/validation-modes.md#repositories-without-ci)
uses local test results for the exact PR commit. An existing PR with a failed
local test can enter diagnosis and repair. Handoff requires passing results
and all required reviews. A missing expected job or inaccessible configuration
cannot establish that a repository has no CI.

Any change invalidates both reviews. Recheck the entire change and rerun local
checks before each fix push. If the request and plan conflict materially, stop
for a human decision. After each push require fresh results for the new head.
Required checks must exist and pass, configured
automated reviews must complete for the current head/cycle, and blocking findings
must be resolved. Missing, skipped required, failed, unavailable, or stale results
cannot be reported as success. Non-blocking findings remain visible in the handoff.

The default observation budget is 90 minutes per head, with two-minute polling
and a three-minute stability window. A timeout produces a blocked handoff with
pending gates and evidence. Success includes the PR URL and commit, both
independent decisions, test results, feedback dispositions, cleanup status
and any pending human approval.

Invoking the skill, listing issues or requesting a PR leaves the agent read-only
until you explicitly approve the exact plan and delivery actions. The agent
presents new or materially revised plans for approval before creating a worktree
or editing files. It records your approval with the plan and reuses it across
handoffs and resumptions. Plan files cannot grant additional permissions or
override host restrictions. The workflow preserves unrelated work and
published history. Merging, deployment, repository-setting changes, issue
reassignment, and additional destructive operations need separate authorization.

## Contribute

Add a directory under `skills/` containing a `SKILL.md` with YAML `name` and
`description`. Match the name to its directory and keep required resources
inside that skill. Document genuine runtime dependencies and support instructions
with observable behavior rather than tests that match wording.

Run package validation, helper tests, and real installation smoke checks:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python scripts/validate_skills.py
.venv/bin/python -m unittest discover -s scripts -p 'test_*.py'
.venv/bin/python -m unittest discover -s skills/pr-review-loop/scripts -p 'test_*.py'
.venv/bin/python scripts/smoke_install.py
```

The smoke check pins `skills@1.8.1` and installs into temporary project
directories for Codex, Claude Code, and OpenCode. It verifies packaged resources
for the full catalog, setup, planning, Dot handoff, both independent reviewers,
PR review and the delivery set. The `validate-skills` CI job runs the same checks.
Review instruction changes against
realistic planning, delivery, dependency, and stale-review scenarios before
submitting a PR.

Licensed under [Apache-2.0](LICENSE).
