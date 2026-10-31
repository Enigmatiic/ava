# Review

Review the current change before it is called done. The author of a change is the worst
person to judge it, so each pass below starts from the diff, without the reasoning that
produced it.

## 1. The diff

On a branch: `git diff $(git merge-base HEAD <default-branch>)...HEAD`. On the default
branch: `git diff HEAD`, plus untracked files. If there is no diff, say so and stop.

## 2. The passes

Run them in parallel when the harness has sub-agents. Give each the diff, never your
conclusions about it.

| Pass | Checks | When |
|---|---|---|
| Requirements — [reviewers/requirements.md](../reviewers/requirements.md) | "Done when" items, requirement IDs, product rules, scope | always |
| Slop — [reviewers/slop.md](../reviewers/slop.md) | code nobody needed, generic interface, filler prose, unproven claims | always |
| Compliance — [reviewers/compliance.md](../reviewers/compliance.md) | `docs/COMPLIANCE.md`, privacy rules | the file exists and the diff touches auth, personal data, AI calls, deletion, payments, links, permissions or release config |
| Clean code and change risk — `common-code-reviewer` | SOLID, dead code, nesting, naming, testability, and the CRAP score of every touched function | always |
| Security — `security-audit`, guidance mode | a lower-trust principal, an accepted input, a crossed boundary, a concrete result, and the smallest source fix | always |
| Correctness | the harness's own code review, if it has one | always |
| Interface | `impeccable` — its detector on the changed files, then `audit` | the diff touches an interface |
| Over-engineering | `ponytail-review`, if installed | the diff adds files, dependencies or abstractions |

The CRAP score reads the coverage report in the workspace (`coverage/lcov.info`, written by
`.ava/verify.sh` when init set it up). Without one, every function is scored at 0 % coverage:
produce the report before the pass, or the scores say nothing.

## 3. Findings

- Check each and every finding against the code before acting on it. A reviewer can be wrong.
- A touched function with a CRAP score above 30 is fixed before the change is called done:
  split it, or cover it with tests. Between 8 and 30, an issue on the current milestone.
- A `confirmed` security finding is fixed now, whatever its severity, with the regression test
  the audit asks for. A `needs_validation` finding becomes an issue that names the missing
  fact.
- Open an issue for every finding that survives ([issue.md](issue.md)).
- Fix now what affects correctness, a requirement or compliance, and close with the commit
  and how you verified.
- Leave the rest open, labelled, on the milestone where it will be done.
- Apply a simplification only if the tests stay green. A piece of flexibility the plan
  justified stays, with a comment naming its limit.

## 4. Report

One line per finding: severity, `file:line`, what, and its state (fixed in `<sha>`, or issue
`#<n>`). If the passes found nothing, say that, and say which passes ran.
