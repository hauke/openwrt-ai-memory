---
name: firmware-utils-bump-conventions
type: convention
description: rules for a tools/firmware-utils "update to Git HEAD" bump — commit list is oldest-first, PKG_SOURCE_DATE is the committer date, PKG_RELEASE never moves, and package/utils/firmware-utils is a separate pin
learned: openwrt/openwrt#24773, 2026-08-19
verified: git log --oneline -8 -- tools/firmware-utils/Makefile; git show 3ec398f0c3 8de418547f 0a1074eb9c
---

Four conventions for `tools/firmware-utils/Makefile` source bumps, all derived
from the tree rather than documented anywhere:

- **The commit list in the body is oldest-first** — the *reverse* of
  `git log --oneline <old>..<new>`. Checked on `3ec398f0c3`, `8de418547f` and
  `0a1074eb9c`: in each, the last line of the body is the new
  `PKG_SOURCE_VERSION`. So a body whose first line is the newest commit is the
  one that departs from convention, not the other way round. Same shape:
  12-char SHA, space, upstream subject.
- **`PKG_SOURCE_DATE` is the committer date of the pinned commit, not the author
  date.** These diverge whenever a maintainer applies a contributor's patch —
  `c9da48613b5d` is authored 2026-07-18 and committed 2026-07-30, and
  `PKG_SOURCE_DATE:=2026-07-30` is correct. It has to be the committer date
  because that is what `TAR_TIMESTAMP` uses (see
  [[pkg-mirror-hash-reproducible]]), so getting it wrong changes the tarball.
- **`PKG_RELEASE:=1` is literal and is never bumped** on a source update — none
  of the last six bumps touched it. Do not apply the generic PKG_RELEASE rule
  here.
- **`package/utils/firmware-utils` is an independent pin and does not have to
  follow.** It is the target-side package, builds only `oseama` and `otrx`, and
  has lagged the host tool by many months for years. A bump to `tools/` needs a
  matching bump there only if the new commits actually touch those two tools.

`Link: https://github.com/openwrt/openwrt/pull/N` plus a second `Signed-off-by`
appear on several of these commits; both are added by the maintainer on apply, so
their absence is not a finding against the author.

The sibling checkout at `harness/repos/firmware-utils` resolves the whole range
(`git log --oneline <old>..<new>`) without touching the GitHub API.
