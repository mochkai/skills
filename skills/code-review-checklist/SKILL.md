---
name: code-review-checklist
description: Checklist for reviewing code changes for correctness, security and test coverage. Use when reviewing a diff, a branch, or before committing.
---

# Code review checklist

## When to use
Use this skill before approving or committing any change: a diff, an agent's branch, or your own work.

## How to review
1. Read the diff end to end first (`git diff <base>..HEAD`). Understand the intent before you judge the details.
2. Go through each section below. Report only real problems, each with `file:line`, what goes wrong, and a suggested fix.
3. Classify each finding as **blocker** (bug, security issue, data loss), **should-fix**, or **nit**. Never block a change on nits.

## Correctness
- Does the change do what the task asked, and nothing it didn't?
- Edge cases: empty, null or undefined, zero, negative, very large values, unicode, duplicates.
- Error paths: are errors caught, surfaced, and not silently swallowed?
- Off-by-one errors, wrong comparison operators, and mutation of shared state.
- Async code: missing `await`, race conditions, unhandled promise rejections.

## Security
- No secrets, tokens or credentials committed (check config files and tests too).
- User input is validated, and queries and shell commands are parameterized rather than string-built.
- No new `eval`, `exec` or dynamic `require`/`import` of user-controlled values.
- File paths from input cannot escape the intended directory (`../`).
- New dependencies are well known, actively maintained and pinned.

## Tests
- New behavior has tests: the happy path plus at least one edge case and one failure case.
- Tests assert on outcomes, not on implementation details.
- No tests were deleted, skipped or weakened to make the suite pass.
- The full suite passes, not just the new tests.

## Maintainability
- Names say what things are, and the code follows the conventions already in the repo.
- No dead code, debug prints or commented-out blocks left behind.
- Public behavior changes are reflected in the README, docs or types.

## Output format
Start with `VERDICT: APPROVE` or `VERDICT: CHANGES REQUESTED`, then list findings grouped by severity.
