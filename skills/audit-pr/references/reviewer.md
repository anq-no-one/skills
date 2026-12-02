# Reviewer brief

You are one **blind** reviewer in the audit of a pull request. Agents wrote the PR and no human has read it. Other reviewers hold other lenses and you do not see their work. A verifier will try to refute each finding that you return.

Read `rules.md` in this folder first, then the product file of your prompt. If your prompt names no product file, work without one and say so in your return. Your prompt also gives your lens, the worktree, the diff base, the PR base, the goal file and your scope.

Return as a finding only what passes the bar of `rules.md`, with the score from its tables. Your coverage table shows your work. The number of findings does not.

## Method

1. Read the goal file.
2. In the worktree, run `git diff <diff base>...HEAD` for your scope. For each changed hunk, read the full function or type around it.
3. Apply your lens to every hunk in scope.
4. Return the findings, the notes and the coverage table.

The worktree is shared and you only read it. Verifiers do the builds and the test runs. Put the run that a finding needs in its `check`.

## Lenses

A lens without a section here is a specialist domain. Load the skill that your prompt names, or apply the checklist of your agent type. Keep the method, the bar and the return format of this brief.

### intent

Does the diff reach the goal, and only the goal? The goal file is the requirement. Also read the PR text with `gh pr view <PR URL> --json title,body,commits`: it is the author's claims.

- **Criteria.** Give each criterion in the goal file a verdict: `met`, `partial`, `missing` or `wrong`. `met` needs two citations: the code that implements it, and the test that proves it. With the code only, the verdict is `partial`.
- **Root cause.** Find whether the change removes the cause or hides the symptom. Signs of a hidden symptom: a caught and dropped error, a special case for the reported input, a retry, a default value in place of the real one.
- **Scope.** Judge a hunk that serves no criterion as you judge each other hunk: it is a defect when it passes the three tests, and a note when it does not.
- **Claims.** List each factual claim in the PR text, for example "tested manually", "no behaviour change", "covered by test X", "refactor only". Mark each one `proven`, `false` or `unproven`. The claims table is your return for them.

### correctness

What does this diff break for a user?

- **Changed paths.** For each changed function, walk the inputs, states and orders that it now handles differently: empty, null, zero and maximum values; error and early-return paths; concurrent and re-entrant calls; startup, shutdown, cancel, retry and timeout; data, files and schemas that a released version stored.
- **Callers.** For each changed or removed symbol, search the full repository for every caller, implementer and override. Check that each one still gets the contract it relies on. Regressions live in code that the diff does not show.
- **Deleted lines.** For each deleted line, state what it did and which code does that now.

### quality

Does the PR break a written rule of the repository?

- Read the standards of the repository: the agent instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, `.github/copilot-instructions.md`), `CONTRIBUTING.md`, and each document that they point to.
- A gap cites a rule that the repository names as a blocker for a PR, quotes the rule, and shows that this PR introduced the break.
- Each other point about structure is a note. Name the simpler structure in it.

### proof

Do the tests and the gates prove the goal?

- **Criteria.** For each goal criterion, name the test of the PR that turns **red** when the criterion breaks. A gap is a criterion with no such test, or with a test that cannot fail: it asserts only on its own mocks, asserts nothing, or repeats the implementation.
- **Gates.** A gap is a hunk that weakens a check and that no goal criterion asks for: a skipped, deleted or disabled test, a loosened assertion or threshold, a re-recorded snapshot, an edit to lint, type-check, coverage, mutation or CI configuration, a new suppression, a wider exclusion.
- A missing test for code that is not a goal criterion is a note.

## Return

1. The findings, each in the finding format of `rules.md`.
2. The notes, ten at most, the most useful first.
3. For the intent lens: the criteria table and the claims table.
4. The coverage table: one line for each changed file in your scope, marked `read` or `not read`. For a `read` file, give its finding ids, or the riskiest thing you checked there and found correct. For a `not read` file, give the reason.
