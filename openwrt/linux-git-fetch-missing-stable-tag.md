---
name: linux-git-fetch-missing-stable-tag
type: tooling
description: The mounted linux.git often lags the point release a kernel-bump PR targets; a bare repo in $SCRATCHPAD with linux.git as an alternates objects store fetches the missing stable tags from git.kernel.org in ~5 s, and `git archive` from it then works exactly like the mount
learned: openwrt/openwrt#24929, 2026-08-29
verified: git --git-dir=stable.git fetch origin 'refs/tags/v6.12.10*:refs/tags/v6.12.10*'   # 4.6 s for v6.12.106+.107 on top of a mount whose newest 6.12 tag was .105
---

`$HARNESS/linux.git` is read-only and its stable tags lag: on #24929 it topped out at
`v6.12.105` while the PR bumped to `.107`, and at `v6.18.46` while `.47`/`.48` existed.
Downloading a 148 MB tarball per revision is not the answer — the mount already holds
99.9 % of the objects, so borrow them:

```sh
cd "$SCRATCHPAD" && git init -q --bare stable.git
echo "$HARNESS/linux.git/objects" > stable.git/objects/info/alternates
git --git-dir=stable.git remote add origin \
    https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
git --git-dir=stable.git fetch -q origin 'refs/tags/v6.12.10*:refs/tags/v6.12.10*'
```

4.6 s, and only the delta crosses the network. Afterwards `git --git-dir=stable.git`
does everything the mount does — `archive <tag>`, `diff --name-only A..B`,
`log --oneline A..B -- <path>`, `show <tag>:<file>`, `tag --contains <sha>` — so the
recipes in [[kernel-patch-apply-check-without-buildroot]] work unchanged against a
release that does not exist in the mount yet. `git archive v6.12.107 | tar x` is 6 s
for the 1.6 GB tree.

Two practical notes:

- **`/tmp` is a 28 GB tmpfs and a 12-target replay does not fit.** Each target copy of
  the tree is 1.6 GB, so 12 of them plus generic is ~21 GB and the *tool harness's own*
  temp dir under `/tmp` fills up, which surfaces as `Command output was lost: the temp
  filesystem … is full` rather than as a script error. `rm -rf` each target tree right
  after its `patch` loop (keep one named tree if you need to read the assembled source),
  which caps peak use at ~3.5 GB.
- **`sha256sums.asc` settles `LINUX_KERNEL_HASH` with no download.**
  `curl -sS https://cdn.kernel.org/pub/linux/kernel/v6.x/sha256sums.asc` is small and
  lists every release; grep the new *and* the outgoing version, so you also prove the
  line being replaced was the right one.
