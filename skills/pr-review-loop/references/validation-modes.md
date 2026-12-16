# Repository-specific validation

Apply only the cases confirmed by the target repository. Default to full
validation with remote checks and all required automated reviewers.

## Advisory review workflows

When repository policy identifies advisory review workflows, repeat
`--advisory-review-workflow PATH` for each verified `.github/workflows/` path.
Verify the workflow at the trusted base or the linked run's revision and
check applicable GitHub rules. Only exempt dedicated reviewer work with no
required checks or required review outcome. The helper records
these Actions runs and their linked checks and statuses in the receipt. Apply
the gate to the remaining checks and triage all submitted findings. Use the same
advisory paths in every phase and receipt revalidation.

## Repositories without CI

Use this path only after confirming that no remote validation checks apply to
this PR. An empty check list alone proves nothing. If CI covers only part of
the change, verify the jobs normally and run uncovered tests in the agent's
checkout where permitted.

For an existing PR without matching local evidence, run the applicable tests
in the agent checkout at the exact PR head. Include failures. Keep a temporary
JSON file outside the checkout with the full head SHA and each test command
and exit code. Omit sensitive arguments.

```json
{"head_sha":"<full PR head SHA>","tests":[{"command":"make test","exit_code":0}]}
```

Pass `--local-test-results PATH` in the full phase. Keep the normal observation
window and required reviewers. Without CI timestamps, require current-commit
review evidence. A timestamp-only approval cannot establish the reviewed commit.

- A terminal result with `local_tests_passed: false` permits diagnosis and
  in-scope fixes once reviewer requirements are met. Require passing tests on
  the corrected source before pushing. Rebuild evidence for the new head.
- For handoff, repeat `--local-test-results PATH` with `--verify-receipt`.
  Require passing tests and an unchanged fingerprint. The caller verifies
  actual execution and coverage.

If remote checks appear, reassess the policy and observe them normally.
Never use local evidence to bypass a missing, failed or inaccessible job.

## Explicit review-first repositories

Default to full validation. Use a review-only phase only when repository
configuration explicitly enables it and defines the early/final check names,
exact deferred status names, trusted controller workflow, and pending description.
The helper supports `--phase review`, repeated `--defer-status`,
`--deferred-workflow`, and `--deferred-description`; never invent those values.
Pass early `--require-check` and the same required reviewers.

Return `reviews_clean` only after early checks, current-head reviews, local
regressions, and finding dispositions pass. Full validation is still outstanding.
The authorized delivery caller owns any verified validation request and then
resumes `--phase full` with every final check and no deferral options. A standalone
review invocation does not grant authority to request someone else's CI.
