---
name: generic-backport-overtaken-by-stable
type: convention
description: an open `generic/backport-X.Y` PR can be overtaken by a stable point release that ships the same upstream commit, and the precedent is to close it in favour of the bump; check with `git log --grep='<upstream sha>'` over a freshly fetched stable range, and prove the PR changes nothing after the bump by comparing the assembled file from (PR series on the old tag) with (base series on the new tag, with fuzz)
learned: openwrt/openwrt#25592, 2026-10-22
verified: git --git-dir=$SCRATCHPAD/stable.git log --format='%h %s' v6.6.159..v6.6.160 --grep=95aca8602ef7   # 5a2b9cc53719, the Hisense/HSGQ SFP quirk
---

Stable picks carry `commit <mainline-sha> upstream.` in the body. So
`git log --grep=<mainline-sha> v<cur>..v<newest>` answers "did a stable release
already ship this backport?" in one line. The mounted linux.git lags the stable
tags (see [[linux-git-fetch-missing-stable-tag]] for the ~8 s fetch), and a release
from the day before the review is not in it. On #25592 a PR that said "not
backported to 6.6 stable because it does not apply cleanly" had been overtaken
by v6.6.160 a day earlier, through the author's own stable submission.

**Precedent: close the OpenWrt PR and let the bump bring the commit in.**
#22812 (main) and #22755 (25.12) carried the same quirk. Once 6.12.83 delivered it
through #22913/#23162, @abajk asked on #22812 for the PR to be closed and asked on
#22755 whether it was still needed, and the author closed both. Earlier in #22812 @abajk
had also said "During kernel version bumps, backported patches are dropped". So
merging first and deleting the patch at the bump is accepted too. It is the
maintainer's call, so present it as a choice, not a blocker. A commit message that
says the patch is "not in stable" has to be corrected if the PR is merged anyway.

**How to prove "merging changes nothing after the bump".** Assemble the touched
file twice: the PR's series on the old tag with `patch -F0`, and the base branch's
series on the new tag with `patch -F3`. Then `diff -u` the two. If they are
byte-identical, the PR's end state equals the post-bump tree. Stable often inserts
the hunk somewhere other than OpenWrt's backport does, because the earlier OpenWrt
backports reorder the context, so comparing the payload alone does not settle it.
The fuzzed replay also tells you which existing patches the coming bump will need
to refresh.

See [[sfp-quirk-fixups-and-patch-followers]] for the 6.6 SFP specifics and
[[kernel-patch-apply-check-without-buildroot]] for the replay loop.
