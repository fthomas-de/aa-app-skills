# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

### Added

- Skills `/commit`, `/push` and `/project-setup` for Alliance Auth apps,
  taken over from a personal setup and made machine-independent: paths,
  WSL use and the database rule now come from a `## AA environment` block in
  `~/.claude/CLAUDE.md` instead of being written into the skills.
- `/push` tags the release commit `v<version>` ("Release <version>") and
  pushes the branch and that one tag together, so the READMEs'
  `pip install git+...@v<version>` works; an existing tag stops it.
- Every `/commit` bumps the version (default +0.0.1) and moves the running
  CHANGELOG entries onto it; `/push` no longer does either and tags the
  version at HEAD.
- `aa-test`, the quiet test runner the `## Release` blocks call, configurable
  through `AA_INSTANCE` and `AA_PYTHON`. Returns the exit code of the test
  run rather than of the log filter. Each project gets its own test database
  (`test_<repo name>` through `EOS_TEST_DB`), so parallel runs in different
  projects do not interrupt each other.
- Templates for `CLAUDE.md`, `CHANGELOG.md`, `docs/HANDOVER.md` and the
  `## AA environment` block.

- `/commit` ends by asking whether to run `/push` next, instead of only
  mentioning it.
- `docs/DECISIONS.md` per app (template in `/project-setup`): the user's
  lasting decisions, sorted by topic, without session dates. `/push` writes
  new decisions there, replacing the entry on the same subject, and no longer
  into HANDOVER; sessions read it only when needed.

### Changed

- `/push` keeps `docs/HANDOVER.md` at 300 lines at most, checks with `wc -l`
  and shortens it before the release commit. Every session reads the file in
  full, and appended version blocks and dated decision lists had grown it to
  114 KB (~31k tokens) in one app. The State section holds only the current
  and the undeployed versions with their prod steps; older ones live only in
  the CHANGELOG. Lasting traps go into the app's `CLAUDE.md`. The HANDOVER
  template loses its Decisions and Traps sections.
- `/commit` reads only the head of `CHANGELOG.md` (running section and newest
  version, Read with `limit`) instead of the whole file, which reaches 114 KB.
- `/commit` skips the translation tests when step 2 was skipped and no
  catalogue under `locale/` changed since the last commit; they could only
  repeat the last result. The summary says they were skipped.

### Fixed

- `/commit` and `/push` delete `.git/CLAUDE_COMMIT_MSG` after a successful
  commit and commit only once the Write succeeded. A leftover file made the
  Write fail ("File has not been read yet") and git committed the previous
  message.
- `/push` writes the tag message to `.git/CLAUDE_TAG_MSG` and tags with
  `-F`, and checks `git tag -n1` before pushing. With `-m "Release <version>"`
  the PowerShell-to-WSL bridge dropped the inner quotes and the tag message
  was only `Release`.
- `/commit` uses quote-free commands (`git log -1 --oneline`, unquoted
  `grep` and `git diff` patterns), which pass through `bash -lc '...'`
  unchanged; the `## AA environment` template says to put commands with
  quotes or `$(...)` into a script file.
