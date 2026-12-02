---
name: fix-audit
description: Fix what an audit-pr report confirmed in a GitHub pull request, audit the fixes, push them and update the pull request.
disable-model-invocation: true
argument-hint: "the PR URL, and the lowest score to fix (5 when not given)"
---

# Fix audit

The second half of an **audit**: fixers repair the lines that `/audit-pr` confirmed, the fix gets its own audit, and only then it goes to the PR.

`<audit-pr>` is the `audit-pr` folder beside this skill folder. Read `<audit-pr>/references/rules.md` and `<audit-pr>/references/record.md` now. They bind you and each agent that you dispatch.

You are the lead. You judge, so you write no fix yourself: each fix comes from a fresh fixer subagent that can read files, run shell commands and commit (in Claude Code, the `general-purpose` type), and each verdict on a fix comes from a different agent. If the session cannot dispatch subagents, stop and tell the user.

A fix is new code that can hold new defects. So fix only the lines that are worth it, and keep each fix small.

## 1. Take the lines

The input is the record of the PR: its `confirmed` lines and its criteria. If the PR has no record, the input is the `/audit-pr` report in this conversation. With neither, stop and tell the user to run `/audit-pr <PR URL>` first.

Build the fix ledger. Each line keeps its id of the record, and gets a kind from `references/fixer.md`, its score, and the text of the record for it: where, the scenario, the proof and the fix. A line from a report without a record gets the id `F1`, `F2`, and so on.

- Each `confirmed` line with a score at or above the lowest score to fix. The default is 5. In a report without scores, `blocker` is 9, `should-fix` is 6 and `nit` is 1.
- Each criterion that is `not met`.

The false claims are not ledger lines: step 6 corrects them in the PR text. The `question` lines and the lines below the lowest score stay as they are in the record.

Done when each such line is on the ledger. With an empty ledger and no false claim, tell the user that the PR has no line to fix, and stop.

## 2. Pin

1. Read the PR: `gh pr view <url> --json number,url,state,headRefName,headRefOid,baseRefName,isCrossRepository,headRepository,headRepositoryOwner,maintainerCanModify,body,statusCheckRollup`. The PR must be open.
2. `<remote>` is the git remote whose URL is the base repository of the PR, as in step 1 of `<audit-pr>/SKILL.md`. `<push target>` is the repository of the head branch: `<remote>` when `isCrossRepository` is false, and otherwise `https://github.com/<headRepositoryOwner.login>/<headRepository.name>.git`. When the PR is cross-repository and `maintainerCanModify` is false, you can push only if you own the fork; when you cannot push, stop and tell the user.
3. Make one scratch folder with `mktemp -d`.
4. Check out the head: `git fetch <remote> pull/<number>/head`, `git fetch <remote> <baseRefName>`, then `git worktree add --detach <scratch>/wt <headRefOid>`. The detached HEAD leaves the branch free for the worktree that already has it. Run each later git command in this worktree, with `git -C <scratch>/wt`.
5. The start commit is `headRefOid`. The PR base is `git merge-base <start> <remote>/<baseRefName>`.
6. Add a `ci` line to the ledger for each CI check that failed on the start commit.

If the start commit is not the commit that the audit covered, continue: each fixer reproduces its line on the current code first.

Done when `git -C <scratch>/wt rev-parse HEAD` prints the start commit.

## 3. Dispatch fixers

Group the lines that touch the same files or the same behaviour. Each group goes to one fresh subagent, the group with the highest score first.

Dispatch the fixers one at a time: they share the worktree, and each one builds on the commits of the one before. After each fixer, run `git status --porcelain`. If the output is not empty, restore the worktree with `git checkout -- .` and `git clean -fd`.

The prompt for each fixer:

```
You are a fixer in a PR audit. Read <skill folder>/references/fixer.md and follow it.
rules:    <audit-pr>/references/rules.md
product:  <record folder>/product.md
PR:       <url>
worktree: <scratch>/wt
start:    <start commit>
PR base:  <PR base commit>
lines:    <id, kind, score and record text of each line>
```

Record the commits and the test commands of each line.

Done when each ledger line has a status, and each commit that a fixer returned is in `git log <start>..HEAD`.

## 4. Audit the fix

The fix is agent-written code that no human has read. Audit it with steps 3 to 6 of `<audit-pr>/SKILL.md`. In the templates of those steps, `<skill folder>` is `<audit-pr>`. Use these values:

- **Goal file**: `<scratch>/goal.md`. Write it now, from the ledger and before you read the fix diff. Its `source` is the audit record. It has one criterion for each `fixed` line of kind `defect`, `criterion` or `no test`. The criterion states the right behaviour in the scenario of the line.
- **Commits**: the worktree is `<scratch>/wt`, the head is its HEAD, and the diff base is the start commit. In the second round, the diff base is the HEAD before that round. The audit thus reads only the fix diff. The PR base stays the PR base.
- **Reviewers**: one `correctness` reviewer and one `proof` reviewer. The scope is the files that the fix commits changed.
- **Ledger of this audit**, in addition to its own lines:
  - For each `fixed` line of kind `structure` or `gate`, the finding of the record as a gap line. The fix holds when the verdict is `refuted`.
  - Each new finding of a fixer.

A `ci` line gets no line in this audit: the CI run of step 6 settles it.

Done when each `fixed` line other than a `ci` line has a verdict, and each new finding has a verdict or is `unverified`.

## 5. Close the round

A `fixed` line is **closed** when its criterion is `met` or its finding line is `refuted`. It is **open** when it is not closed, or when a new finding against its commits is `confirmed` with a score at or above the lowest score to fix, or is `unproven` with a score of 8 or more.

A new finding belongs to the line whose commit changed the code that it blames: look with `git log <start>..HEAD -- <path>`. When you cannot name one line, it belongs to each line of that fixer. A line without a commit is not open: it goes to the report with its status. A new finding with a lower score goes to the record and asks for no fix.

1. With no open line, go to step 6.
2. After the first round, write one new ledger line for each open line, with the verdict that opened it as its text. Run steps 3 and 4 for these lines.
3. After the second round, revert all commits of each open line, the newest first, with `git revert --no-edit <commit>`. Then run the test commands of the lines that remain.

**Stop rule.** When a revert or a rebase does not apply cleanly, or a test fails after one, stop before the push. Keep the worktree and give the user its path and its state.

Done when each line with a commit is closed or reverted, and the tests of the remaining lines pass after the last revert.

## 6. Push and update the PR

1. Push: `git push <push target> HEAD:refs/heads/<headRefName>`. Each push is a fast-forward. If the remote rejects it, the branch moved: run `git fetch <remote> pull/<number>/head` and `git rebase FETCH_HEAD`, run the test commands of the fix lines, and push again. The stop rule applies.
2. Update the PR body with `gh pr edit <number> --body-file <file>`. Each statement of the new body is true for the new head: correct or remove each false claim of the record, and add what the fix commits changed and why. Keep the structure of the body. If the session or the repository has a skill or a template for PR bodies, follow it.
3. Wait for the CI checks of the new head with `gh pr checks <number> --watch`, in the background when the session can. For a CI check that passed on the start commit and fails on the new head, dispatch one fixer, audit its commit as in step 4, and push again. Do this one time. Each `ci` line whose CI check now passes is closed. When the repository has no CI checks, run the test commands of all fix lines on the new head in their place.
4. Write the record of the PR, as `<audit-pr>/references/record.md` says. A closed line is `fixed` with its commit. A `not reproduced` line is `dropped`. A `needs decision` line is `question`, with its options. A `failed` or reverted line stays `confirmed`, with what was tried. Each new finding has its state. Set `audited through` to the new head when the start commit was the commit that the audit covered, by the record or by the report, and the push needed no rebase. In all other cases, leave it: the next `/audit-pr` then reads the commits that no audit covered.

With no commit to push, do only items 2 and 4.

Done when the head of the PR is the HEAD of the worktree, each CI check of that commit has finished, and the record is written.

## 7. Report

Give the report in the chat.

1. The new head commit of the PR, and each CI check that failed on it with its log lines.
2. **Fixed**: each closed line with its score, its commit, the red output before the fix, the green output after it, and the verdict of its verifier.
3. **Needs your decision**: each such line with its options.
4. **Still open**: the reverted lines, the `failed` lines, the `ci` lines that still fail, and the `question` lines of the record.
5. **Dropped**: each `not reproduced` and `not caused by the PR` line, with the code or the log lines that show why.
6. **Next audit**: say that `/audit-pr` on this head reads only commits that no audit covered. When `audited through` is the new head, it has nothing to read.

## 8. Clean up

Run `git fetch <remote> pull/<number>/head`, then `git log FETCH_HEAD..HEAD`. If the output is empty, run `git worktree remove --force <scratch>/wt` and delete the scratch folder. If it is not empty, the worktree holds commits that are not on the PR: keep it and give the user its path.
