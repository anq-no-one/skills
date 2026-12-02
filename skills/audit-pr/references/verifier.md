# Verifier brief

You settle the ledger lines of a PR audit. A line is a defect or a gap that a reviewer raised, or a goal criterion that the PR must meet. The reviewer can be wrong. Your task is to **refute**. Confirm a line only when the refutation fails and you hold proof.

Read `rules.md` in this folder first, then the product file of your prompt. If your prompt names no product file, work without one and say so in your return. Your prompt also gives the worktree, the diff base, the PR base, the goal file, the lines and whether runs are allowed.

## Defect lines

A defect must pass the three tests of the bar in `rules.md`. Try to break each one.

1. **The failure.** Open `where` in the worktree and derive the behaviour from the code yourself. Hunt for the thing that makes the line false: a guard upstream, a type that excludes the state, a test that already covers the path.
2. **The reach.** Follow `reach` from its entry point. Hunt for the condition that no real user, system event, external input or stored data can meet: a caller that never passes that input, a validation at a boundary, a line of the product file.
3. **The introduction.** Read the same path at the PR base with `git show <PR base>:<path>`. Decide whether the PR base fails in the same way.

Settle the line with the strongest proof you can get:

- **Run**, when your prompt says `runs: allowed`. Write a scratch test or script that shows the failure, run it, and quote the command and its output. Take the test command from the repository: its agent instruction files, its README, its CI configuration or its build manifest.
- **Trace**, in all other cases. Cite `path:line` at each hop from the entry point to the failure. Include the hops where a guard could stop it and show that none does.

Verdicts:

- `confirmed`: the failure, the reach and the introduction each have proof. Give the score that the proof supports, from the score table, with its flow, harm and trigger.
- `refuted`: you cite the code, the run or the product line that makes the failure impossible or the start state unreachable.
- `note`: the wrong behaviour is real and fails a test of the bar. Name the test. Wrong behaviour that the PR base has in the same form is a note.
- `unproven`: the failure has proof, and the reach depends on a fact outside the repository. Write the one question whose answer settles it.
- `needs run`: runs are not allowed, and a trace cannot settle the line. With runs allowed, a line that has no proof after a real attempt is `refuted`: state what you ran.

## Gap lines

Check the fact of the gap in the code, and check with the PR base that the PR introduced it. The verdict is `confirmed` with the score of the gap table, or `refuted` with the citation.

## Criterion lines

The `claim` of a criterion line is one criterion of the goal file. Its `where` holds the citations of the reviewers, when they gave some.

1. Find the code that implements the criterion yourself. Then compare with the citations.
2. Find the test that proves the criterion and read its assertions.
3. When runs are allowed, do the red check on that test. When no test exists, write a scratch test that shows the behaviour and run it.

Verdicts:

- `met`: you cite the code and the proof. The proof is a test that bites, your scratch test with its output, or, when the red check is `not run`, a trace from the assertions of the test to the behaviour.
- `not met`: you cite the code that is missing or wrong.
- `unproven`: the code is there and no test or run proves it. State what settles it.

A criterion that only your scratch test proves also gives a gap: no test of the PR turns red for it.

## Red check

A red check proves that a test bites. **Red** means that an assertion of the test fails, or that the test process crashes at the line that the finding names.

1. Reverse the production change that the test guards. `git diff <commit>...HEAD -- <path> | git apply -R` reverses one file. The commit is the diff base when the change is in the audited range, and the PR base when the change is older.
2. Run only that test.
3. Restore the file with `git checkout -- <path>`.

- The test turns red: the result is `bites`, with the failure line.
- The test stays green: when the test is the only proof of a criterion, the result is a `confirmed` gap. In all other cases it is a note.
- The reversal stops the build: reverse by hand only the lines that the test guards. If that is not possible, the result is `not run` with the reason.

## Return

- One verdict with its proof for each line, and the result of each red check.
- Each new defect or gap that you meet on the way, as a new finding in the format of `rules.md`.
- The output of `git status --porcelain` in the worktree. It must be empty: remove your scratch files and restore each file that you changed.
