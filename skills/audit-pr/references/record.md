# Audit record

The record makes the audit converge. A commit that was audited is not audited again, a line that was settled stays settled, and a fact that the user gave is not asked for again.

## Files

The folder is `$AUDIT_RECORDS/<owner>-<repo>/`. When `AUDIT_RECORDS` is not set, it is `~/.claude/audits`. The record stays outside the repository, so an audit writes nothing into the code that it reads.

- `product.md`: what the user said about the product. All PRs of the repository share it, and each reviewer, verifier and fixer reads it. It has two lists:
  - `Core flows`: the flows that the product cannot lose. The score table of `rules.md` reads this list.
  - `Facts`: one line each, with the date. For example, what an external system sends and what it never sends, or which versions are still in use.
- `pr-<number>.md`: the record of one PR.

If `product.md` does not exist, create it with the two empty lists. Tell the user that each flow scores as `other` until the core list has lines, and ask for the core flows in the report.

## Record of a PR

- `PR`: the URL.
- `audited through`: the last commit that an audit covered.
- `goal`: the source, the requirement, and each criterion with its verdict and its proof.
- `lines`: each ledger line in full, in the finding format of `rules.md`, with three more fields: its state, the proof or the citation that settles it, and the commit at which it was settled. A line keeps its id for the life of the PR, and a new line gets the next free number.
- `notes`: one line each.
- `false claims`: one line each.

The states of a line:

- `confirmed`: a verifier confirmed it and no fix is on the PR. A `failed` or reverted fix leaves the line here, with one sentence about what was tried.
- `unverified`: its score is 4 or less, so no verifier read it.
- `question`: the line waits for an answer of the user. Write the question, and the options when a fixer gave some.
- `refuted`.
- `fixed`: with the fix commit.
- `dropped`: a fixer did not reproduce it. Write the code that shows why.
- `accepted`: the user decided to leave it. Write the reason.

## Rules

- **A settled line stands.** A line is settled in the states `refuted`, `unverified`, `fixed`, `dropped` and `accepted`. Each note is settled too. Drop a new finding that names the same defect as a settled line or as a note. The one exception: `git diff <settled commit> HEAD -- <path>` shows a change at the lines that the new finding cites. If that commit no longer exists, the settled line stands.
- **An open line keeps its place.** A line is open in the states `confirmed` and `question`. A new finding that names the same defect joins the open line: the line keeps its id.
- **The verdict reads the whole record.** An open line counts in the verdict and in the report of each later audit, until it is settled.
- **The word of the user settles a question.** When the user states a fact about the product, add it to `product.md` with the date. When the user decides about a line, change its state. Do both in the turn in which the user says it.
- Write the record in full at the end of each audit and of each fix.
