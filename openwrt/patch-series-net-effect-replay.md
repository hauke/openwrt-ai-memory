---
name: patch-series-net-effect-replay
type: tooling
description: to find kernel/package patches a PR adds and later cancels (add-then-revert layering, common when a PR preserves another author's commits), replay the pre-existing series, `git init`+commit, apply only the PR's new patches, and read `git diff --stat`/`git diff` — a file absent from the stat was fully undone
learned: openwrt/openwrt#25470, 2026-09-30
verified: see recipe; on #25470 it showed ipq9574.dtsi net-zero after 0368+0369+0380 and 0365/0366/0367/0373 fully reverted by 0378
---

Recipe (kernel target series; same idea for `package/kernel/mac80211/patches/<drv>/` over the
`backports-<ver>.tar.zst` from the dl cache):

    tar xf /home/hauke/openwrt/dl/linux-<ver>.tar.xz -C "$SCRATCHPAD"; cd "$SCRATCHPAD/linux-<ver>"
    for p in <wt>/target/linux/generic/{backport,pending,hack}-X.Y/*.patch; do patch -p1 -sN -F0 -i $p; done
    NEW=$(git -C <wt> diff --name-only --diff-filter=A upstream/main...HEAD -- target/linux/<t>/patches-X.Y/ | xargs -n1 basename)
    # apply the target's patches that are NOT in $NEW, then:
    git init -q . && git add -A && git commit -qm base
    for b in $NEW; do patch -p1 -N -F0 -i <wt>/target/linux/<t>/patches-X.Y/$b; done   # prints offsets too
    git add -A && git diff --cached --stat

Reading it: a file the new patches touch but that is missing from the stat is net-zero; grep the
net diff for a patch's `+` lines to tell which intermediate patch survived. `patch` leaves `*.orig`
files when a hunk applied with offset — ignore them in the stat, but they flag patches that were
`git format-patch` exports rather than `make target/linux/refresh` output.

Takes ~1 min for qualcommbe 6.18 (80 patches) plus the generic series. A host compile of the touched
objects is the natural next step, see [[kernel-driver-compile-check-on-host]] (on a tree that already
has the series applied, `make allnoconfig` + the explicit `.o` targets took ~5 s).

See also [[kernel-patch-apply-check-without-buildroot]].
