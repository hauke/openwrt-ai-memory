---
name: cherry-pick-source-may-be-reverted
type: tooling
description: A SHA named in a `(cherry picked from commit …)` trailer can be one that main later reverted; `git merge-base --is-ancestor` still says "contains", so check for a revert instead
learned: openwrt/openwrt#24437, 2026-08-20
verified: git log --oneline upstream/main --grep="This reverts commit <sha>"
---

Containment does not validate a cherry-pick source: a reverted commit stays an
ancestor of `main` forever, so `git merge-base --is-ancestor <sha> upstream/main`
answers "yes" for a commit whose content is no longer in the tree. The check that
actually decides it:

```sh
git log --oneline upstream/main --grep="This reverts commit <sha>"
git log --oneline upstream/main -- <one file the commit touched>   # shows revert/re-apply pairs
```

OpenWrt reverts and re-applies for administrative reasons, not only for breakage —
on 2026-06-16 Paul Spooren reverted four merged AP-32x commits (`b85b7fd14c`,
`eccf49c9f8`, `3ee64a736c`, `7ef7a3581a`) with *"Wrong Signed-off-by line was used,
reverting and re-applying"*, then re-applied them as new SHAs with identical content
(a `Test Dev <dev@example.org>` sign-off from the merging client, per Djfe on #20738).
A backport prepared before that day names the dead SHAs, which is harmless to the
diff and wrong in the trailer; the earlier revision of #24437 did exactly that.

So when reviewing a backport, resolve each trailer SHA and check both that it is on
`main` **and** that nothing on `main` reverts it. Where a revert/re-apply pair exists,
the trailer should name the re-applied commit. Complements
[[backport-check-changed-line-dependencies]], which is about the changed line's
dependencies rather than the provenance of the source commit.
