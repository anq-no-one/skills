---
name: audit-pr
description: Audit an agent-written GitHub pull request before you trust it. Blind reviewers find defects, fresh verifiers try to refute each one, and a record makes the next audit start where this one ended.
disable-model-invocation: true
argument-hint: "the PR URL, and `full` to audit all commits again"
---

# Audit PR

An **audit** of a pull request that agents wrote and that no human has read. It answers three questions: does the PR reach the goal of its ticket, does it break something for a user, and how much does each defect matter. Each answer rests on **evidence**, not on a **claim**.

Read these two files now. They bind you and each agent that you dispatch.

- `references/rules.md`: evidence and claims, the bar that a finding must pass, the score tables from 1 to 10, and the finding format.
- `references/record.md`: the record that makes a second audit start where the first one ended.

You are the lead. You pin the PR, write the goal, dispatch the agents, check their work and report. Reviewers and verifiers are fresh subagents that can read files and run shell commands (in Claude Code, the `general-purpose` type), and each one reads its own brief. If the session cannot dispatch subagents, stop and tell the user. Your prompt to an agent is the template of the step and nothing more: an agent that gets your theory returns it confirmed.

The audit needs `git` and an authenticated `gh` with read access to the repository.

## 1. Pin

The argument is the PR URL.

1. Read the PR: `gh pr view <url> --json number,url,title,body,headRefName,headRefOid,baseRefName,files,additions,deletions,commits,closingIssuesReferences,statusCheckRollup`.
2. The current repository must be the repository of the PR. If it is a different one, stop and tell the user which repository to open.
3. `<remote>` is the git remote whose URL is the base repository of the PR (`git remote -v`): usually `origin`, and often `upstream` in the clone of a fork. Fetch the commits: `git fetch <remote> pull/<number>/head`, then `git fetch <remote> <baseRefName>`. The PR base is `git merge-base <headRefOid> <remote>/<baseRefName>`.
4. Read `product.md` and the record of the PR, as `references/record.md` says. Then find the range:
   - **Full**: the PR has no record, or the argument has `full`, or `git merge-base --is-ancestor <audited through> <headRefOid>` fails. The diff base is the PR base, and the scope is all changed files.
   - **Delta**: all other cases. The diff base is `audited through`. The scope is the files that are in both `git diff --name-only <audited through> <headRefOid>` and `git diff --name-only <PR base>...<headRefOid>`. This keeps out the files that only a merge of the base branch changed.
   - **Done**: a delta with an empty scope. Set `audited through` to `headRefOid` in the record, give the report of step 7 from the record, say that the PR has no new change, and stop.
5. Make one scratch folder with `mktemp -d`. All files of the audit go there.
6. Check out the head commit: `git worktree add --detach <scratch>/wt <headRefOid>`.

Done when `git -C <scratch>/wt rev-parse HEAD` prints `headRefOid`.

## 2. Write the goal

If the record has a goal, copy it to `<scratch>/goal.md` and go to step 3.

Write the goal before you read the diff, so that it states what was asked and not what was built.

1. Find the ticket id in `closingIssuesReferences`, the PR title, the branch name and the PR body. Read the ticket: a GitHub issue with `gh issue view`, a ticket of another tracker with the tracker tool that the session has. The ticket description is the requirement. Ticket comments are claims. If the PR names a ticket that you cannot read, stop and ask the user for the requirement.
2. Write `<scratch>/goal.md`:
   - `source`: the ticket link. When the PR names no ticket, the source is `author-stated` and the requirement is the purpose that the PR title and body state.
   - The requirement, word for word.
   - Numbered criteria. Each criterion is one behaviour that code or a run can show.
   - The parts of the requirement that no criterion can check, marked `not checkable`.

Done when each sentence of the requirement maps to a criterion or to `not checkable`.

## 3. Dispatch blind reviewers

Dispatch all reviewers in one message, each as a fresh subagent.

- `intent`, one reviewer.
- `correctness`, one reviewer for each 600 changed lines. Divide the scope along module borders.
- `quality`, one reviewer.
- `proof`, one reviewer.
- One specialist, only when the goal itself is in its domain: a specialist agent type of this session, or a review skill of the session or the repository. Its lens is its domain.

The prompt for each reviewer:

```
You are a reviewer in a PR audit. Read <skill folder>/references/reviewer.md and follow it.
lens:      <lens> | <domain>, with the skill <skill name>
PR:        <url>
worktree:  <scratch>/wt
head:      <headRefOid>
diff base: <diff base>
PR base:   <PR base>
goal file: <scratch>/goal.md
product:   <record folder>/product.md
scope:     all changed files | <file list>
```

Then compare the coverage tables with the scope of step 1. Dispatch one more correctness reviewer for the files that no correctness reviewer marked `read`. A file that an agent cannot read as code, such as a binary, a lock file or generated output, stays `not read` and goes to the report.

Done when each changed file is `read` by a correctness reviewer or is on your `not read` list with its reason.

## 4. Build the ledger

The ledger is the list of lines that the verifiers must settle. A line has an id, a kind (`defect`, `gap` or `criterion`) and the fields of the finding format. Number the new lines after the last id of the record.

1. Merge the findings that name the same defect and keep the higher score.
2. Apply the record, as `references/record.md` says: drop each finding that a settled line answers, and join each finding that an open line names to that line.
3. Check each score against the tables of `references/rules.md` and the product file. Correct a score that the tables do not give.
4. Write each finding with a score of 4 or less to the record as `unverified`. It gets no verifier.
5. Put on the ledger: each other finding, each open line of the record whose `where` is in the scope, and a criterion line for each criterion of the goal file. The `claim` of a criterion line is the criterion, and its `where` holds the citations of the intent reviewer. In a delta audit, a criterion keeps its recorded verdict when the scope has neither the code file nor the test file of its proof.

The notes go to the record and not to the ledger.

Done when each finding is on the ledger, or in the record as `unverified`, or dropped with the record line that answers it.

## 5. Dispatch verifiers

Each verifier is a fresh subagent. Group the lines by code area, five lines at most for each verifier.

1. First, the finding lines with a score of 5 to 7, with `runs: not allowed`. Dispatch these verifiers together in one message and wait for all of them.
2. Then, the criterion lines, the finding lines with a score of 8 or more, and each line that came back as `needs run`, with `runs: allowed`. Dispatch these verifiers one at a time, because runs share the worktree. After each one, run `git -C <scratch>/wt status --porcelain`. If the output is not empty, restore the worktree with `git checkout -- .` and `git clean -fd` in it.

The prompt for each verifier:

```
You are a verifier in a PR audit. Read <skill folder>/references/verifier.md and follow it.
worktree:  <scratch>/wt
head:      <headRefOid>
diff base: <diff base>
PR base:   <PR base>
goal file: <scratch>/goal.md
product:   <record folder>/product.md
runs:      allowed | not allowed
lines:     <id, kind and the fields of the finding format for each line, without `evidence` and `fix`>
```

A new finding from a verifier goes through step 4 and then to a different verifier. When a verifier stops before it returns, dispatch a new one for its lines.

Done when each defect line and each gap line has a verdict with its proof (`confirmed`, `refuted`, `note` or `unproven`), and each criterion line has one (`met`, `not met` or `unproven`).

## 6. Check the verdicts yourself

The report of a subagent is a claim.

1. For each criterion line, and for each finding line that a reviewer or a verifier scored 8 or more, with any verdict, open the cited lines and read them. For a run, read the quoted command and its output. A wrongly refuted line of this kind is the worst error of an audit.
2. For each `confirmed` line, check that the proof shows each test of the bar, and that the score is the one that the tables give for the proven flow, harm and trigger. Correct a wrong score and say so in the report.
3. If the proof does not show what the verdict says, give the line to a new verifier or change the verdict to `unproven`.
4. Read the head commit of the PR again. If it moved, the report says which commit the audit covers.

Done when you read the proof of each such line with your own tool calls.

## 7. Report

Give the report in the chat. It covers the lines of this audit and the open lines of the record. Each line of the report carries `path:line` or a command with its output.

1. **Verdict**, with the PR URL, the audited commit, the range and the source of the goal.
   - `FIX FIRST`: a criterion is `not met`, or a `confirmed` line has a score of 8 or more.
   - `NOT PROVEN`: no such line, and a criterion is `unproven` or a `question` line has a score of 8 or more.
   - `PASS`: all other results.
2. **Goal**: a table with each criterion, its verdict and its proof.
3. **Must fix (8 to 10)**: each `not met` criterion and each such `confirmed` line, the highest score first. Give the score with its flow, harm and trigger, then where, the scenario, the proof and the fix.
4. **Worth fixing (5 to 7)**: the same, for each such `confirmed` line.
5. **Your call**: each `question` line as one question to the user, with the score that it gets if the answer makes it real.
6. **False claims** in the PR text.
7. **No action (1 to 4)**: each line with a score of 4 in one line. Then the number of lines with a lower score, of refuted lines and of notes, with the path of the record that holds them. Then each refuted line that a reviewer scored 8 or more, with the citation that refutes it.
8. **Not covered**: the `not read` files, each red check with `not run`, and each CI check that is not green on the audited commit.

## 8. Write the record and clean up

1. Write the record of the PR, as `references/record.md` says. `audited through` is the audited commit.
2. Run `git worktree remove --force <scratch>/wt`, then delete the scratch folder.

The audit ends with the report. Fixes to the PR, and comments on the PR or the ticket, are the user's next request. When the record has a `confirmed` line with a score of 5 or more, or a criterion that is `not met`, tell the user that `/fix-audit` does it.

## After the report

When the user answers a question of the report, states a fact about the product or decides about a line, update `product.md` and the record as `references/record.md` says. Then give the changed verdict.
