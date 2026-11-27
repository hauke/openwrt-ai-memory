---
name: pr-currency-checks-against-main
type: tooling
description: Two checks for whether a PR is still current. `git merge-tree` against today's main exposes a `PKG_RELEASE` bump that main has since made identically (GitHub still says MERGEABLE and the bump silently vanishes). `gh search prs` finds an older open duplicate of a small user-reported fix.
learned: openwrt/openwrt#25479, 2026-10-11
verified: T=$(git merge-tree --write-tree upstream/main HEAD) && git diff --stat upstream/main "$T"
---

**A `PKG_RELEASE` bump can be swallowed by main.** The worktree's PR base is
often days or weeks behind `upstream/main`. If main has since bumped the same
package from the same old value to the same new value, a 3-way merge resolves the
Makefile hunk to "already applied". The merged tree then carries the code change and
**no** bump. GitHub still reports MERGEABLE. A plain `git am` or `patch -F0` instead
fails with "Reversed (or previously applied) patch detected". Check:

```sh
git show upstream/main:<pkg>/Makefile | grep PKG_RELEASE   # vs the PR's base value
T=$(git merge-tree --write-tree upstream/main HEAD)
git diff --stat upstream/main "$T"                         # Makefile absent = bump lost
```

#25479 (wifi-scripts, 2 → 3) collided this way with `eb8cbaeebd`, which made the same
2 → 3 change after the PR was opened. The fix is to rebase and renumber.

When the shared clone is read-only, `git merge-tree --write-tree`
can write the test merge objects in scratch while reading the clone’s
objects through an alternate. Run the comparison in the same environment.

```sh
mkdir -p "$SCRATCHPAD/merge-objects"
common_dir=$(git rev-parse --path-format=absolute --git-common-dir)
export GIT_OBJECT_DIRECTORY="$SCRATCHPAD/merge-objects"
export GIT_ALTERNATE_OBJECT_DIRECTORIES="$common_dir/objects"
tree=$(git merge-tree --write-tree upstream/main HEAD)
git diff --stat upstream/main "$tree"
```

Verified with #26807 at 6a542e83a8 against ec116e3b3e. Commit
0e66e1c745 absorbed the hostapd 7 to 8 release bump. FormalityCheck
passed the release audit against the PR commit’s parent, while the
test merge against main had no Makefile delta.

**Search for duplicates before reviewing a small fix.** User-reported bugs with the
fix written into the issue attract several PRs:

```sh
gh search prs --repo openwrt/openwrt "<keyword>" --state open --json number,title,updatedAt
```

That search turned up #24637, which carried the identical one-liner seven weeks
before #25479, and through it the issue (#22855) that neither commit message
referenced. Read the duplicate's review too. Its open objections tell the maintainer
which of the two to take.

See also [[pkg-release-not-bumped-on-release-branches]] and [[issue-reference-trailer-convention]].
