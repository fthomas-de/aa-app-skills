---
name: push
description: >
  Publishes the committed state of an Alliance Auth / Django app: update
  docs/HANDOVER.md (at most 300 lines) and docs/DECISIONS.md for a fresh
  session, release commit and tag v<version>
  (the version /commit set), then push branch and tag - without asking when
  nothing stood out, otherwise ask first. Expects the work to be committed
  with /commit, which already bumped the version and split the CHANGELOG.
  Reads everything app-specific from "## Release" in
  the app's CLAUDE.md and everything machine-specific from
  "## AA environment". Only on an explicit /push.
disable-model-invocation: true
---

# Push

One or more committed states become a version in the remote, plus a handover
a new session can continue from without prior knowledge. No tests, no
version bump, no CHANGELOG split here - all of that happened at `/commit`.

Talk to the user in their language; files and commit messages stay English.

Setup as in `/commit`: `## AA environment` for the machine (usually in
`~/.claude/CLAUDE.md`, possibly overridden in `CLAUDE.local.md`), only the
`## Release` section of the project's `CLAUDE.md` for the app. If either is
missing, stop and suggest `/project-setup`. Run every command - git
included - the way `Shell` says.

## 0 · Check the starting point

- `git status -s`: if uncommitted code changes are lying around, stop, name
  them (which files, briefly what) and settle both in one question: should
  they be committed first (with `/commit`), and should the push happen
  anyway? A release commit only takes the handover files along
  (`docs/HANDOVER.md`, `docs/DECISIONS.md`, `CLAUDE.md`).
- `git log --oneline @{u}..HEAD`: the commits that go out. If the list is
  empty, stop and say so.
- `<version>` is the one in the `Version file` at HEAD. It must differ from
  the one at `@{u}` (`git diff @{u} -- <file>`); if not, the commits did not
  go through `/commit` - stop and say so. Versions of earlier unpushed
  commits go out untagged; only `<version>` gets a tag.

## 1 · Write the handover

Every session reads `docs/HANDOVER.md` in full at the start, so it stays at
**300 lines at most**. Update it so that a new Claude session can continue
right away - rewrite sections, never append; the file describes a moment,
the history is the CHANGELOG's job:

- **State**: replace the section. It holds only the current version with its
  date and the versions not deployed yet, each with its prod steps
  (migrations, `collectstatic`, recomputation). Older versions live only in
  the CHANGELOG - no per-version history, no counts per version.
- what the app does today, in two or three sentences
- open points, known bugs, sensible next steps
- state of the dev instance (unapplied migrations, seeded data)

Delete what is outdated. No sections like "Decisions of the <date> session".
Two things go elsewhere:

- **Decisions** of the user that hold for good and cannot be seen in the
  code go into `docs/DECISIONS.md`, sorted by topic, without a session date.
  Replace the entry on the same subject instead of adding one, delete
  superseded ones. If the file is missing, create it in the shape of
  `/project-setup`'s `templates/DECISIONS.md` and say so.
- **Lasting traps and rules** go briefly into the app's `CLAUDE.md`.

HANDOVER keeps its note that `docs/DECISIONS.md` is read only when needed
(`grep` or one section); add it if missing.

Then `wc -l docs/HANDOVER.md`. Over 300: shorten it before the release
commit - outdated points and whatever repeats the CHANGELOG, `CLAUDE.md` or
`DECISIONS.md` go first - and report lines before → after.

## 2 · Release commit

Stage the handover files step 1 changed by path. Write the message with the
Write tool to `<repo>/.git/CLAUDE_COMMIT_MSG`, then
`git commit -F .git/CLAUDE_COMMIT_MSG && rm .git/CLAUDE_COMMIT_MSG` - never
through a heredoc. Commit only after the Write succeeded, in a later message;
if it fails ("File has not been read yet"), read the file and write again
first, or git commits the stale message. Subject
`Release <version>`, ending with the attribution line from the session's
system context, if there is one.

Then tag that commit, so `pip install git+...@v<version>` works:

- The tag `v<version>` must not exist yet: `git rev-parse -q --verify
  refs/tags/v<version>` (must print nothing) and `git ls-remote --tags origin
  refs/tags/v<version>` (must print nothing). If it exists in either place,
  do not move, delete or overwrite it - show where it points and ask.
- Write `Release <version>` with the Write tool to
  `<repo>/.git/CLAUDE_TAG_MSG`, then, in a later message,
  `git tag -a v<version> -F .git/CLAUDE_TAG_MSG && rm .git/CLAUDE_TAG_MSG`
  on the release commit. Never `-m "..."`: the PowerShell-to-WSL bridge drops
  inner double quotes, and the tag message ends up as just `Release`.

## 3 · Push

First compare with the remote: `git fetch`, then
`git rev-list --count HEAD..@{u}` (must be 0) and `git ls-remote origin
<branch>` against `git rev-parse @{u}` (must match - a release can have been
left behind locally). `git ls-remote --tags origin refs/tags/v<version>`
must still print nothing; locally `v<version>` must point at the release
commit (`git rev-parse v<version>^{commit}` equals `git rev-parse HEAD`),
and `git tag -n1 -l v<version>` must show `Release <version>` in full - if
not, do not move or delete the tag, show it and ask.

**Push without asking** when all of this holds:

- Step 0 found no uncommitted code changes, no empty commit list and a
  bumped version.
- The release commit and the tag went through.
- The remote is not ahead of `@{u}`, all comparisons above match, and the
  tag is not on the remote yet.
- Nothing else in this run raised a question, an error or a surprise.

Then push the branch and this one tag together:
`git push origin <branch> v<version>` - never `--tags`, never `--force` - and
say in the summary that it was pushed without asking.

**Otherwise ask first** and wait for a yes, naming what stood out:

> Push `<branch>` and tag `v<version>` to `<remote>`: version <remote's> →
> <version>, <n> commits (<subjects, short>). Stood out: <what>. Push anyway?

If the push fails (the remote is ahead), do not rebase or merge - show the
situation and ask.

## 4 · Summary

Short, about six lines at most:

- version remote's → pushed, branch, remote, hash of the release commit, tag
  `v<version>` (pushed or not)
- pushed commits (count, subjects)
- what the CHANGELOG lists under the pushed versions (keywords)
- what HANDOVER.md names as next steps, its line count (and before → after
  if step 1 shortened it)
- note: start a new session for the next topic
