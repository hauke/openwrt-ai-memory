---
name: backport-preserves-upstream-author
type: convention
description: Cherry-picks onto openwrt-NN.NN keep the upstream commit's author — 789 of 789 on 25.12, adapted ones included — and no CI job checks it
learned: openwrt/openwrt#24781, 2026-08-20; #25586, 2026-10-04
verified: git log --format='%H%x01%ae%x01%B%x02' upstream/main..upstream/openwrt-25.12 | (compare each commit's %ae with the author of the SHA in its "(cherry picked from commit …)" trailer)
---

A backport commit on a release branch keeps the **author** of the commit it was
picked from; the backporter appears only as a trailing `Signed-off-by`. Measured
on `openwrt-25.12`: of the 789 commits in `upstream/main..upstream/openwrt-25.12`
that carry a resolvable `(cherry picked from commit <sha>)` trailer, **789** have
the same author e-mail as their source. Zero exceptions.

That holds for backports that were *adapted*, not only verbatim ones. 58 of those
789 carry a bracket-note adaptation line, and the shape they all use is:

```
<upstream body, verbatim>
Signed-off-by: <original author>
Link: https://github.com/openwrt/openwrt/pull/NNNN
(cherry picked from commit <sha>)
[ fix conflict error ]            <- what the backporter changed
Signed-off-by: <backporter>
```

`7865e4bfae` and `6b3892c9d1` are the pattern to point at. `git cherry-pick -x`
produces exactly this and preserves the author for free; rewriting the author to
the backporter is the failure mode, and it is invisible to CI — the bot's
`FormalityCheck / Git & Commits` job only wants the *commit's own* author to have
a matching `Signed-off-by`, so a rewritten author passes green.

Checking it is one command per commit: compare `git log -1 --format=%ae <pr-commit>`
against `git log -1 --format=%ae <sha-from-the-cherry-pick-trailer>`.

**The author *date* is preserved too.** Measured 2026-10-04 (openwrt/openwrt#25586): **879 of
888** resolvable cherry-picks on `openwrt-25.12` have the same `%at` as their source. A fresh
author date with the right author name therefore marks a commit re-created by hand
(`git commit --author=…`) rather than picked. Diff its file list against the `main` commit, because
that is how a second file goes missing. On #25586 the dropped file was a `hack-*/780` refresh.
Same loop as above, comparing `%at` instead of `%ae`.

See also [[pkg-release-not-bumped-on-release-branches]] and
[[backport-check-changed-line-dependencies]].
