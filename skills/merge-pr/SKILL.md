---
name: merge-pr
description: >-
  Safely merge one GitHub pull request after checking repository state, PR
  eligibility, CI, review status, and a fresh code review, approving it first
  when the user is a requested reviewer. Supports PR numbers and URLs, preserves
  merge commits by default, supports legitimate non-default base branches, and
  cleans up the merged branch when appropriate. Naming the pull request is the
  go-ahead for the approval and the merge. --auto-merge, for a pull request the
  user has already seen, skips the review and all questions but still approves;
  it never bypasses hard blockers. Use only when the user invokes it by name.
argument-hint: "[<number-or-url>] [--no-review] [--comment] [--auto-merge]"
disable-model-invocation: true
---

# Merge PR

Merge one pull request per run, then clean up its branch when safe.

## Contract

Allowed: approve the selected pull request when the user is a requested reviewer
(step 8), merge it, delete its remote head branch when appropriate, switch to an
existing local base branch and fast-forward it, and delete the local head branch
with `git branch -d`. Never edit code, fix review or CI findings, post replies
(`respond-pr` owns them) or a findings comment (`review-pr --comment`), create
commits, rebase, reset, stash, amend, force-push (step 10's lease-guarded branch
deletion is the one exception), squash or rebase-merge unless the user or
`--auto-merge` picks it in step 7, close without merging, or create releases,
tags, or version commits. Blockers that need code changes go to `respond-pr`,
`fix-pr`, or `delegate-task`, then back through `review-pr`. If the environment
blocks a Git or GitHub mutation, report it rather than working around it.

## Invocation

```text
merge-pr [<number> | <PR URL>] [--no-review] [--comment] [--auto-merge]
```

- Naming the pull request, by number or URL or by picking it from the list
  below, is the go-ahead for the merge and for any approval in step 8; the run
  asks for it again only for the reasons step 7 lists. A request such as
  "approve the PR" never narrows the run to the approval.
- No PR: list open pull requests and ask which. Unlike the other PR skills,
  never default to the current branch's pull request, since a merge cannot be
  undone. With none open, say so and stop; with more than four, print them as a
  numbered list and ask for the number.
- `--no-review` skips the fresh `review-pr` pass, visibly. Nobody reviewed the
  code then, so the run never approves the pull request. It adds nothing to
  `--auto-merge`, which still approves.
- `--comment` is forwarded to `review-pr`, which still asks before posting.
  Reject it with `--no-review` or `--auto-merge`, which leave nothing to post.
- `--auto-merge` is for a user who has already seen the pull request and vouches
  for it. It skips steps 4 to 6 and every question in step 7, unless the user
  also asks to see the plan or to wait first. Step 8 still approves when the
  pull request awaits the user's approval, which replaces the user's own earlier
  change request. The plan and the report show `Review: skipped by --auto-merge`
  and claim nothing about feedback that was not read. It never means "ignore
  unsafe state": the hard blockers and all other steps still apply.

Read `AGENTS.md` and `CLAUDE.md`; they may set the base branch convention, merge
method, branch deletion policy, whether review may be skipped, and extra gates.
Ask when they conflict materially.

## 1. Resolve the repository and PR

Derive `<dir>`, `<origin-slug>`, and `<slug>` as `review-pr` does:
`<origin-slug>` is `owner/name` from the `origin` URL, HTTPS or SSH, without
`.git`. With a URL, `<slug>` is the URL's `owner/name`; otherwise, when
`origin` is a fork (`gh repo view <origin-slug> --json isFork,parent`), a
number resolves in the fork's parent, so `<slug>` is the parent's
`owner/name`; else `<slug>` is `<origin-slug>`. A pull request inside the fork
itself needs its URL. Compare slugs case-insensitively. Use `git -C <dir>` and
`--repo <slug>` throughout; never guess from an unrelated current repository.
Without a PR:

```bash
gh pr list --repo <slug> --state open --limit 100 \
  --json number,title,isDraft,headRefName,baseRefName,url
```

Read the chosen one:

```bash
gh pr view <number> --repo <slug> --json \
  number,title,state,isDraft,mergeable,mergeStateStatus,reviewDecision,author,\
headRefName,headRepositoryOwner,headRepository,isCrossRepository,baseRefName,\
url,headRefOid,statusCheckRollup,comments,reviews,reviewRequests
```

`<headRefOid>`, `<base-branch>` (`baseRefName`), and `<head-branch>`
(`headRefName`) below come from this read; `<user>` is
`gh api user --jq .login`. The merge target is `<base-branch>`, which need not
be the default branch.

Local steps (2, 6, 11, and the remote branch deletion in 10) need `<dir>` to be
a clone whose normalized `<origin-slug>` is `<slug>`. When it is not, as for a
URL from another repository or a number resolved in a fork's parent, skip them
and report each as skipped.

## 2. Local working-copy safety

Do not switch branches yet. Run `git status --short`, `git branch
--show-current`, `git fetch origin`, and `git fetch origin pull/<number>/head`;
the last makes `<headRefOid>` local even for a fork pull request, whose commits
no `origin` branch carries. If `git -C <dir> rev-parse FETCH_HEAD` is not
`<headRefOid>`, the head moved since step 1: read the pull request again and
repeat the fetch once; if `FETCH_HEAD` still differs, stop and report that the
head keeps moving.

A dirty tree does not block the remote merge, since the merge does not touch
the local branch, but work out whether it blocks the post-merge switch: any
tracked modification, staged or not, does, since the switch would carry it onto
the base; an untracked file does only when its path exists on the base. Never
reset, stash, clean, discard, or carry user modifications onto another branch
because Git happens to allow it.

A local `<head-branch>` is the pull request's only when `git -C <dir>
merge-base --is-ancestor <head-branch> <headRefOid>` passes and, for a
cross-repository pull request, it tracks the fork: `git -C <dir> config
branch.<head-branch>.merge` is `refs/pull/<number>/head`, or
`branch.<head-branch>.remote` is the head repository's URL or a remote with
that URL. When a local `<head-branch>` fails the ancestor test, report the
commits `<headRefOid>` lacks (`git -C <dir> log --oneline
<headRefOid>..<head-branch>`) before proposing.

If local work blocks only cleanup, the merge may proceed; say in the step 7 plan
that cleanup will stay incomplete. If local state makes the merge itself
ambiguous, stop and name the paths.

## 3. Eligibility

Stop on any hard blocker:

- state is not `OPEN`, or the pull request is a draft;
- `mergeable` is `CONFLICTING`;
- the review decision is `CHANGES_REQUESTED`;
- branch protection or `mergeStateStatus` blocks it;
- a required check failed, timed out, was cancelled, or is still queued,
  running, pending, or expected;
- the state is too unknown to establish merge safety.

The pull request awaits the user's approval when `reviewRequests` names `<user>`
directly (compared case-insensitively; a team request does not count) and
`<user>` is not the author. The missing approval then does not stop the run
here, since step 8 gives it: neither a `REVIEW_REQUIRED` decision, nor a
`BLOCKED` that the missing review can explain, nor `CHANGES_REQUESTED` when
`<user>` is the only reviewer whose latest verdict in `reviews` requests
changes; that last case is a reason to ask in step 7, and the plan names the
change request. Every other hard blocker still stops it.
With `--no-review` but not `--auto-merge`, these keep their normal effect; when
they stop the run, say that the flag rules out the approval.

Interpret `mergeStateStatus`: `DIRTY` is a conflict; `BLOCKED` is a protection,
review, or check requirement to inspect; `UNSTABLE` needs its cause found
before proceeding; `BEHIND` is a hard blocker, since `gh pr merge` refuses a
head that is behind its base, and is never auto-updated. GitHub computes
mergeability lazily and often returns `UNKNOWN` right after a push: wait a few
seconds and read again once; a second `UNKNOWN` is never assumed safe.
Repository-specific semantics may override these. An empty check rollup means
**no checks ran**, not that they passed; show `Checks: none ran` in the
proposal and the report. Never weaken or bypass branch protection.

The rollup does not mark required checks; read them with
`gh pr checks <number> --repo <slug> --required --json name,state,bucket`.
Judge each by its `bucket`, not the exit code, which counts a cancelled check
as neither failed nor pending: `fail`, `cancel`, and `pending` are hard
blockers. Exit 1 with `no required checks reported` means no reported check is
marked required, not that the base requires none; a required check that never
reported still shows in `mergeStateStatus`. Exit 1 with `no checks reported`
means nothing ran; treat it like the empty rollup. Exit 1 from an API error is
a command failure, not data. A failing or pending non-required check is not a
hard blocker, but name it in the proposal and the report (`Checks: 1 failing,
not required: coverage`); a failing one is a reason to ask in step 7.

## 4. Review feedback

With `--auto-merge`, skip steps 4 to 6.

`comments` and `reviews` carry no thread state, so read review threads through
GraphQL (`<owner>` and `<name>` from `<slug>`):

```bash
gh api graphql --paginate -f owner=<owner> -f name=<name> -F number=<number> \
  -f query='
  query($owner: String!, $name: String!, $number: Int!, $endCursor: String) {
    repository(owner: $owner, name: $name) { pullRequest(number: $number) {
      reviewThreads(first: 100, after: $endCursor) {
        pageInfo { hasNextPage endCursor }
        nodes { isResolved path line
          comments(first: 50) { nodes { author { login } body } } } }
    } } }'
```

Show only feedback still relevant to merging: unresolved threads
(`isResolved: false`) with actionable requests or questions, change requests,
and material concerns. Leave out resolved threads, approvals, bot chatter, CI
notifications, and conversation. Acting on feedback belongs to `respond-pr`.

## 5. Fresh review

Unless `--no-review` was given, run `review-pr` from `<dir>` against this pull
request and its actual base, passing its URL rather than a bare number so
`review-pr` resolves the same repository, and forwarding `--comment` only when
supplied. If the harness cannot invoke one skill from another, read
`../review-pr/SKILL.md` and follow it inline; if neither works, stop and say
so, since only `--no-review` and `--auto-merge` merge without it. Proceed only
when it reports **no blocking findings**, or when its only blocking findings are
non-required checks that step 3 already named, which step 7 asks about;
otherwise stop and report them. Without `--auto-merge`, only a report of **no
blocking findings** lets step 8 approve; without that report, a missing approval
that blocks the merge stops the run. With `--no-review`, show
`review: skipped by --no-review` so an unreviewed merge never looks reviewed.

## 6. Base relationship

```bash
git -C <dir> merge-base origin/<base-branch> <headRefOid>
git -C <dir> rev-list --count origin/<base-branch>..<headRefOid>
git -C <dir> rev-list --count <headRefOid>..origin/<base-branch>
```

Report unusual ancestry. Never rebase, merge the base into the head, or update
the pull request branch.

## 7. Propose the merge

Read the allowed merge methods, the base branch's rules, and whether the base
uses a merge queue:

```bash
gh repo view <slug> --json \
  mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed,deleteBranchOnMerge
gh api repos/<slug>/rules/branches/<base-branch>
gh api graphql -f owner=<owner> -f name=<name> -F number=<number> -f query='
  query($owner: String!, $name: String!, $number: Int!) {
    repository(owner: $owner, name: $name) {
      pullRequest(number: $number) { isMergeQueueEnabled } } }'
```

The method is a merge commit, which preserves the branch commits. If
`mergeCommitAllowed` is false, a `required_linear_history` rule applies, a
`pull_request` rule's `allowed_merge_methods` omits `merge`, or instructions
set another method, ask with the plan which allowed method to use; never pick
`--squash` or `--rebase` yourself. Only `--auto-merge` settles this without
asking, by taking the first allowed one: the method the instructions set, a
merge commit, squash, then rebase. When `isMergeQueueEnabled` is true, step 9
adds the pull request to the base's merge queue instead of merging it: show
`Method: merge queue`.

Delete the remote head branch only for a same-repository branch
(`isCrossRepository` false) whose `author.login` is `<user>`, that is not
protected (`gh api repos/<slug>/branches/<head-branch> --jq .protected` is
false), and that is neither long-lived nor kept by the instructions. Keep fork
branches, protected or long-lived branches, and uncertain ownership, and say
why. When `deleteBranchOnMerge` is true, GitHub may delete the head at merge
time whatever this skill decides; warn when that hits a branch to keep.

```text
Merging #42 <title>

Base: development
Head: feat/cache
Method: merge commit
Mergeable: yes
Checks: passed
Review: no blocking findings
After merge: delete remote feat/cache (yours, unprotected)
```

Include any unresolved material feedback. When step 8 will approve, add
`Approve as: <user> (requested reviewer)` below `Review:`. Show the plan as text
in the reply, then continue to step 8 without asking, unless one of these
applies; with `--auto-merge`, only the last one counts:

- a non-required check fails (step 3), including one that `review-pr` reports
  as blocking (step 5);
- step 4 found unresolved material feedback;
- `<user>`'s own earlier change request is still outstanding (step 3);
- the merge method needs a choice;
- the user asked in the invocation to see the plan or to wait first.

Then ask once, in plain text, never inside a question dialog; one yes covers the
approval and the merge. Anything else worth saying, such as that nothing shows
the change was tested, goes in the plan and is not a reason to ask.

## 8. Re-check and approve immediately before merging

The plan goes stale. Fetch the pull request again and compare state,
draft status, head SHA (`headRefOid`), mergeability, `mergeStateStatus`, review
decision, required checks, base branch, and whether it awaits the user's
approval. If the head SHA or any material state changed since the review or the
plan, stop and show the new state.

When it awaits the user's approval and step 5 or `--auto-merge` allows one,
approve `<headRefOid>`:

```bash
gh api repos/<slug>/pulls/<number>/reviews \
  -f event=APPROVE -f commit_id=<headRefOid>
```

If that fails, stop and report it. Otherwise read the pull request again: the
review decision, reviews, review requests, and `mergeStateStatus` may have
changed through the approval, and everything else must still match. GitHub may
not have recomputed yet, so treat a `mergeStateStatus` still at `BLOCKED` like
`UNKNOWN` in step 3: wait and read once more. If a hard blocker remains, such as
another required reviewer, or anything else changed, stop and report `Approved
#42, not merged` with the reason. Never dismiss or undo the approval, and name
it in every report from here on.

## 9. Merge

Merge with the method from step 7; replace `--merge` only with the `--squash`
or `--rebase` picked there:

```bash
gh pr merge <number> --repo <slug> --merge \
  --match-head-commit <headRefOid>
```

`<headRefOid>` is the head SHA that was re-checked in step 8, so GitHub rejects
the merge if anything was pushed since. If it does, stop and show the new state;
never drop `--match-head-commit` or retry automatically.
When step 7 found a merge queue, this command adds the pull request to the
queue instead of merging it; step 10 handles that state.

Never pass force or bypass options such as `--admin` to `gh pr merge`, nor
`--delete-branch`, which also deletes the local branch and switches branches.

## 10. Verify the merge and delete the remote branch

```bash
gh pr view <number> --repo <slug> --json \
  state,mergedAt,mergeCommit,url,headRefName,baseRefName
```

Require `state = MERGED` and record the merge commit. A quiet command is not
proof of success. With a merge queue, `state` stays `OPEN` after a successful
step 9: report `Queued #42 in the merge queue`, distinct from both merged and
failed, and skip the remote deletion and step 11, since nothing merged yet.

When step 7 allows deleting the remote head branch, skip it when `gh pr list
--repo <slug> --head <head-branch> --state open` lists another pull request,
which the deletion would close. Otherwise check it, then delete it:

```bash
git -C <dir> ls-remote --exit-code origin refs/heads/<head-branch>
git -C <dir> push origin \
  --force-with-lease=refs/heads/<head-branch>:<headRefOid> \
  --delete refs/heads/<head-branch>
```

Exit 2 means it is gone, as GitHub's auto-delete may already have removed it;
any other non-zero exit is an error to report, not a deletion. When the SHA it
prints is not `<headRefOid>`, a commit was pushed after the merge: keep the
branch and say so. The lease only guards the deletion against the same race.

## 11. Local cleanup

Run these only after the remote merge succeeded, each per the rules below it:

```bash
git -C <dir> switch --no-guess <base-branch>
git -C <dir> pull --ff-only origin <base-branch>
git -C <dir> branch -d <head-branch>
```

Switch only when the checked-out branch is the pull request's (step 2), the
tree does not block the switch, and a local `<base-branch>` exists; skip the
switch when the base already is checked out. With no local base, keep the head
branch checked out and say so; `--no-guess` keeps Git from creating one. On any
other branch, stay there: update an existing local base with
`git -C <dir> fetch origin <base-branch>:<base-branch>`, which refuses a
non-fast-forward, and keep the local head branch, since `-d` would test it
against its upstream or HEAD rather than the base.

Delete the local head branch only when it exists, it is the pull request's
(step 2), the base is checked out, and it is not checked out in another
worktree; otherwise keep it and say why. After a squash or rebase merge, delete
it only when `git -C <dir> merge-base --is-ancestor <head-branch> HEAD` passes,
HEAD being the updated base; otherwise keep it and report it.
Use `--ff-only` unless the repository requires otherwise, and never create a
local merge commit to update the base. Use `-d`, never `-D`. If any cleanup
command fails, stop cleanup and report it. When cleanup is skipped or
incomplete, keep "PR merged successfully, local cleanup incomplete" distinct
from "PR merge failed", and name the paths or reason.

## 12. Report

Check `git status --short --branch` and `git branch`, then report each part
separately. When step 1 skipped the local steps, report the local lines as
skipped instead, since this checkout is not the pull request's repository. When
step 8 approved, add `Approval: given as <user>` below `Review:`. With
`--auto-merge`, add the `Method:` line from the plan below `Merge commit:`:

```text
Merged #42: Feature: Add cache support
Merge commit: abc1234

Checks: passed
Review: no blocking findings
Remote branch: deleted
Local base: development updated
Local branch: deleted
Current: development, clean
```

Never claim the local repository is clean or current when cleanup was skipped.
