---
name: commit
description: >-
  Create focused commits from the current working tree: group changes by
  atomic intent, propose the plan unless an auto flag skips that confirmation,
  stage narrowly, validate each group before committing, and ask before
  pushing. Uses feat, fix, improvement, chore, docs, and test types by default.
  Never rewrites history or creates release commits, except a release-metadata
  commit the release skill requests.
argument-hint: "[--auto-commit] [--auto-push] [--auto-all] [--dir <dir>] [--message <msg>] [<path>...]"
---

# Commit

Turn the current working tree into commits that are each atomic and easy to
review, revert, and cherry-pick. The goal is not the fewest commits.

## Contract

Allowed: narrow staging, `git commit` for approved groups (unless an `--auto-*`
flag skips that confirmation), and `git push` after separate approval or an
auto-push flag. Never amend, rebase, reset, force-push, revert user work,
create or delete branches (publishing the current branch with `git push -u` is
not creating one), create release or version commits (the only exception is a
release-metadata commit the `release` skill requests), stage broadly with
`git add .` or `git add -A`, bypass hooks with `--no-verify`, or edit `.git`
directly. If Git write access is blocked, report the operation instead of
working around it.

## Invocation

- `--auto-commit` skips confirmation before committing.
- `--auto-push` skips confirmation before pushing.
- `--auto-all` skips both.
- `--dir <dir>` names the repository root; the default is the current
  repository's root. Every Git command in this skill runs as `git -C <dir>`.
- `--message <msg>` makes the whole scope a single commit with `<msg>` as its
  exact message. It counts as a requested message, so step 4's rule against
  versions in subjects does not block it.
- Positional arguments are always paths relative to that root, never a root.

The auto flags skip confirmation only, never inspection, grouping, safety
checks, or validation.
Genuinely ambiguous grouping is still asked about.

Paths set a scope, whether the user passes them or a caller such as
`create-pr`, `release`, or `respond-pr` does. With a scope, inspect, group,
stage, and commit only within it, and leave everything outside it untouched. If
the index holds staged changes outside it, stop and ask; never commit them in a
scoped run. Without paths, the scope is the whole working tree.

A caller may name hunks within the scope as the user's pre-existing work: leave
them unstaged through step 3's patch staging, and ask when that is not safe.

## Conventions

Read every `AGENTS.md` and `CLAUDE.md` in the repository first, skipping `.git`,
`node_modules`, and `vendor`. Precedence: explicit repository instructions, then
established recent history, then this skill. Ask when instructions conflict
materially. Add no tool-attribution, generated-by, or AI co-author trailers
unless the repository requires them.

## 1. Inspect

With a scope, limit the status and diff commands with `-- <paths>`:

```bash
git status --short --untracked-files=all
git branch --show-current
git diff --stat
git diff --cached --stat
```

With a scope, also run `git diff --cached --name-only` without the path filter,
so staged changes outside the scope are seen (see Invocation).

Stop and ask before committing when plain `git status` names a merge, rebase,
cherry-pick, or revert in progress, since a commit would conclude or join it,
or when `git branch --show-current` prints nothing (detached HEAD). When nothing
is left to commit, within the scope if there is one, go to step 8.

Read the relevant diffs and every untracked file before grouping; never infer
intent from filenames. Do not commit secrets, `.env` values, keys, logs, caches,
build output, large generated artifacts, archives, or binaries unless they are
clearly intended repository content.

## 2. Protect existing staged work

The user's index is protected. Never unstage user-staged content without
approval, absorb unrelated staged changes into a new commit, or replace the
index wholesale. Preserve staged work that already forms a coherent commit. If
staged and unstaged hunks of one file cannot be separated safely, ask.

## 3. Group by atomic intent

Group by what changes accomplish, not by directory or file type. The test:

> Could this part reasonably be reviewed, reverted, or cherry-picked without
> the other part?

If yes, it is probably a separate commit. A fix travels with its regression
test, a feature with its tests, a manifest change with the lockfile update it
caused, a rename with the references that keep the repository working, and
source with documentation that is genuinely part of the same public change.
Independent fixes, unrelated features, standalone doc or formatting cleanup,
unrelated workflow or config work, an unrelated lockfile refresh, and skill or
instruction edits unrelated to the runtime change split apart. File type alone
is never a reason to split.

Atomic does not mean one commit per feature branch. A group is too broad when
its subject cannot describe every file precisely, or it holds several
independently understandable changes a reviewer would have to separate
mentally. There is no file-count cap, since a mechanical rename may touch many
files, but a large group always gets a second decomposition pass looking for
clean seams: independent behavior, separate fixes, separate public contracts,
migration or config work, standalone docs, unrelated maintenance. When in
doubt, split.

When one file holds hunks for different commits, stage only the current
commit's hunks through a patch mechanism the harness controls reliably, never
an interactive one. If selective staging is not safe, ask.

## 4. Commit messages

| Type | For |
|---|---|
| `feat:` | new behavior, capability, or export |
| `fix:` | broken or incorrect behavior, configuration, or workflow corrected |
| `improvement:` | reworking behavior that already worked, with nothing added or fixed |
| `docs:` | documentation only |
| `test:` | adding or changing tests only |
| `chore:` | maintenance, dependencies, lockfiles, formatting, internal cleanup, instructions, skills |

`feat` and `fix` are the default pair. Prefer `fix` whenever something was
actually wrong and `feat` whenever anything was added, however small. A
documentation-only change is `docs`, even when it corrects an error. `chore` is
narrow: a change to what a consumer can do or what runs is not a chore. These
match the `create-pr` branch prefixes, so a pull request's commits can share
its kind. Use other types only when repository instructions say so.

Lowercase types, matching recent history
(`git log --no-merges -20 --pretty=format:"%h %s%n%b"`): use scopes such as
`fix(api): handle duplicate requests` when the repository consistently does.

```text
feat: add request validation
fix: preserve null serialization
improvement: resolve the audience check during token validation
docs: document cache configuration
test: cover duplicate request handling
chore: update repository skills
```

Subject-only by default. Add a body only when the user or repository asks for
one, recent history treats bodies as normal, or non-obvious context genuinely
belongs in history; never to narrate implementation, validation, or tool
activity. No package versions in subjects unless requested (`--message`
counts).

## 5. Propose the plan

Unless auto-commit applies, show the plan in the reply as the text block below
and ask for approval in plain text, never inside a question or choice dialog;
revise it before staging when the user changes groups or messages.

```text
Commit 1: fix: preserve null serialization
Files:
- src/serialization/deserialize.ts
- tests/serialization/deserialize.test.ts

Commit 2: docs: document serializer behavior
Files:
- docs/serialization.md
```

## 6. Stage, validate, commit

For each group in turn:

1. Stage only that group, then confirm with `git diff --cached --stat` and
   `git diff --cached` that the index holds exactly the intended commit plus any
   preserved staged state that belongs to it.
2. Validate the staged group: always `git diff --cached --check`, plus checks
   matching the scope and repository instructions (tests, build, or typecheck
   for code; the regression test for a fix; a docs build for docs). Leftover
   conflict markers from `--check` block the commit; show its other findings,
   such as intentional Markdown hard breaks or CRLF line ends, and ask. Only
   `--check` sees the index alone: tests, builds, and typechecks run on the
   working tree, so they also see the unstaged changes of later groups; say so
   in the report when that matters. For the same reason, a check that already
   ran in this run is not repeated for a later group while the working tree is
   unchanged; its result stands. Passing checks do not excuse an obviously wrong
   diff. If a required check fails, do not commit; stop at that group, leave
   later groups uncommitted, never push the partial set, report it with the
   group left staged, and change code only when the user asked this workflow to
   fix it. Report checks that were skipped or impractical.
3. Run `git diff --cached --name-only` without a path filter; if it lists a
   file outside the group, stop and ask. Then `git commit -m "<message>"`; if
   it fails (a hook rejection, a signing failure), stop as for a failed check:
   report it, no push. Otherwise run `git status --short`.

If the working tree changes unexpectedly mid-workflow, stop and re-inspect.

## 7. Report

```text
Created:
- a12bc34 fix: preserve null serialization
- d45ef67 docs: document serializer behavior

Validation:
- bun test passed
- bun run typecheck passed

Branch: feat/serialization
```

Mention skipped or failed validation; do not narrate each Git command.

## 8. Push

Push after all commits are created and reported, asking first unless
`--auto-push` or `--auto-all` applies. The remote is the one a caller such as
`create-pr` names, else the upstream's; otherwise check the plausible remotes,
and never silently pick an unusual one when several are plausible. Push only
the current branch, always with an explicit refspec, so Git configuration
cannot widen or redirect the push:

```bash
git push --no-follow-tags <remote> HEAD:refs/heads/<current-branch>
```

When the branch has no upstream, add `-u` to publish it; that is not creating a
branch. When the upstream's branch name differs from the current branch, ask.
Never `git push --all`, push tags, force-push, or push from a detached HEAD;
ask when no safe target is clear.

Every push lists the commits it carries that this run did not create, from
`git log --oneline @{u}..HEAD` or, without an upstream,
`git log --oneline HEAD --not --remotes`. When there are any, always ask:
`--auto-push` and `--auto-all` never cover them. When there was nothing to
commit but such commits exist, offer to push them the same way.
