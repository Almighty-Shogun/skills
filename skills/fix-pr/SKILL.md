---
name: fix-pr
description: >-
  Diagnose and fix GitHub Actions failures on a pull request. Resolve the PR,
  group failing checks by root cause, verify each failure, show a concise
  diagnosis and proposed fix for user approval, apply approved local changes
  through isolated sub-agents, validate independently, and never commit or push
  automatically.
argument-hint: "[<number-or-url>]"
---

# Fix PR

Diagnose and fix GitHub Actions failures on one pull request. General review
belongs to `review-pr`, reviewer feedback to `respond-pr`, and merging to
`merge-pr`.

## Contract

Approved fixes change the working tree only. Commits and pushes go through the
`commit` skill when the user wants them; this skill never commits, pushes,
amends, rebases, creates or deletes branches, or reruns workflows
(`gh run rerun`). Stay within the approved failure scope, follow repository
conventions, and protect unrelated uncommitted work.

Read every `AGENTS.md` and `CLAUDE.md` that applies and follow them; they
override this skill's defaults, and when two conflict, ask which wins. Give
each sub-agent the rules it needs.

## Resolve the PR

Use the PR URL when given, else the number, else the pull request for the
current branch, resolving `<dir>`, `<origin-slug>`, and `<slug>` as steps 1 and
2 of `review-pr` do (`../review-pr/SKILL.md`); if that file cannot be read,
stop and say that `review-pr` is missing. If none resolves, or several
plausibly could, list the open pull requests and ask as its step 2 does; never
guess.

Reading checks and CI logs may proceed read-only. Before any local
reproduction or edit, read the head:

```bash
gh pr view <number> --repo <slug> \
    --json state,headRefName,headRefOid,headRepository,headRepositoryOwner
git -C <dir> status --short
```

Unless `state` is `OPEN`, only report: checks on that pull request can no
longer re-run.

Require that the current branch is `headRefName`, `HEAD` is `headRefOid`, and
`<origin-slug>` is the head repository (`headRepositoryOwner.login` and
`headRepository.name`, compared case-insensitively). A fork pull request passes
only when `origin` is that fork, as when its author runs this; `<slug>` is then
the fork's parent, unless a URL names a pull request inside the fork. Otherwise
diagnose from CI evidence or `gh pr diff` without local runs, ask **This
checkout is not the PR head. Switch to it, or continue without local runs or
edits?**, and run the head check again before any edit; never run
`gh pr checkout` automatically.

Record the paths `git status` lists and the diff of each. With uncommitted
changes the tree is not the PR head for reproduction, so reproduce nothing
locally; an approved fix may still be applied, and validation then leaves those
paths' pre-existing changes out of the diff it checks.

## Failing checks

Read failed, timed-out, and meaningfully cancelled checks. Leave successful
output out of context unless comparing against it isolates a failure.

```bash
gh pr checks <number> --repo <slug> --json name,state,bucket,workflow,link
gh run view <run-id> --repo <slug> --log-failed
```

With `--json`, `gh pr checks` exits 0 whatever the check states, so read
`bucket` (`fail`, `pending`, `cancel`); exit 1 means no checks were reported
or the command failed. Take `<run-id>` and `<job-id>` from the `link` field
(`.../actions/runs/<run-id>/job/<job-id>`). `gh run view` refuses while another
job of the run is still running; then read the finished job's log with
`gh api repos/<slug>/actions/jobs/<job-id>/logs`.

When nothing failed, report that, naming any checks still running, and stop;
likewise when no checks were reported. Otherwise diagnose only completed
failures, and name the checks still running.

GitHub Actions only. For an external provider (Buildkite, CircleCI, Jenkins,
and the like), report the check, its status, and its link, and never infer a
cause from logs you cannot read.

Group failures by root cause: four jobs failing on one compile error are one
root cause and one piece of work. Classify each as a code failure, workflow or
configuration failure, infrastructure failure, external dependency failure,
secret or access failure, flaky failure, or unknown. Never change application
code to compensate for an infrastructure failure.

## Diagnose

Give each independent root cause its own diagnosis sub-agent, with only its
failing checks, the decisive log excerpt, the relevant repository context, and
the commands to reproduce. When the head check passed on a clean tree,
reproduce locally where practical, using the same test, build, typecheck, lint,
or workspace command. When it did not, or runner-only behavior, platform
differences, secrets, or hosted services make that impossible, work from the CI
evidence and say so. A red workflow alone does not establish a cause.
Diagnosis sub-agents that run local commands share the working tree and its
outputs, caches, and ports, so run them one at a time.

Start each sub-agent in this skill with an explicit model and effort level:
`medium` whenever it is enough, `high` only for work that proves harder, such as
an unclear root cause or a subtle cross-file change, and lower for simple
read-only work.

```text
Check(s): <affected checks>
Classification: <category>
Cause: <verified or best-supported root cause>
Evidence: <decisive evidence only>
Local reproduction: <command and result, or why not practical>
Proposed fix: <short direction>
Confidence: <high | medium | low, where useful>
```

A rerun that passes does not prove a flaky failure fixed: establish
repeatability where practical, note the conditions and frequency, and tell real
flakiness from transient infrastructure.

Never print, recover, or copy secret values. When a required secret or setting
is unavailable, name it, explain the failure, and stop unless the user can
resolve it safely.

## Approval

Before changing anything, show the diagnosis and proposed fix as text in the
reply, however confident it is, ask in plain text, never inside a question
dialog, and wait for explicit approval:

```text
Check: test / Linux

Cause:
PaginationTests fails because page 0 is now accepted by the public boundary.

Evidence:
The failing assertion and local reproduction both confirm the regression.

Proposed fix:
Restore page validation at the public boundary.
```

## Never weaken CI to make it green

Deleting or skipping tests, loosening assertions, disabling linters, suppressing
compiler or type errors, removing matrix entries, adding `continue-on-error`,
lowering coverage thresholds, or bypassing security checks is acceptable only
when it is the correct behavior by the project's actual requirements. A
workflow file may change when the workflow itself is wrong: confirm it is the
real cause, that the application is not simply failing correctly, and that
required coverage is not reduced.

## Implement and validate

Assign each approved root cause to an isolated implementation sub-agent with
the approved diagnosis, the failing checks, the fix direction, and the relevant
code. The sub-agents share the working tree, so run them one after another
unless their file sets are disjoint. Each returns:

```text
Status: Applied | Not applied
Files changed: <files>
What changed: <summary>
Local checks: <commands and results>
Remaining issue: <only when applicable>
```

Then a fresh validation sub-agent checks the original failure, the approved
diagnosis, the actual diff (less the recorded pre-existing changes), the
relevant local checks, regressions, and whether CI strictness was weakened,
without relying on the implementer's account. A concrete defect it finds gets
one targeted fix and another validation; avoid open-ended repair loops.

## Report

Local fixes trigger no new CI run until they are committed and pushed, so say
the changes are ready for `commit --dir <dir> <changed paths>`, naming any
recorded pre-existing changes in those paths as the user's work, which `commit`
leaves unstaged. Never promise green CI before a post-fix run confirms it. A run
triggered independently may be inspected.

```text
Root causes found: 2
Fixes applied: 2
Local validation: passed
GitHub re-run: pending commit/push
```

Also name infrastructure or external failures that could not be fixed,
unresolved flaky failures, and secret or configuration issues needing the user.
Keep diagnoses short and human: the check, the cause, the decisive evidence, the
fix direction, with no log dumps, implementation diaries, attribution, or
remarks about the work being focused or minimal.
