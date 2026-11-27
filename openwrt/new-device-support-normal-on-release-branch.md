---
name: new-device-support-normal-on-release-branch
type: false-positive
description: Backporting brand-new device support to `openwrt-NN.NN` is routine, not an overreach — 58 commits on openwrt-25.12 since it branched add a new board DTS — so a `[25.12] add support for <board>` PR needs no justification for existing
learned: openwrt/openwrt#24548, 2026-08-22
verified: git log --format='%h %s' upstream/main..upstream/openwrt-25.12 --diff-filter=A -- '*/dts/*.dts' '*/boot/dts/*/*.dts' | wc -l
---

"New hardware support belongs on `main`, not on a stable branch" is a plausible-sounding
objection and it is wrong for this project. Of the 890 commits on `openwrt-25.12` since
it branched (measured 2026-08-22), **58 add a new board `.dts`** — TP-Link ER605 v1,
Teralink TL3020, Aruba AP-32x, Globitel BT-R320, Cudy WR3000U v1, Wavlink WL-WNT100X3,
CMCC MR3000D-CI, Linksys MR9000 and so on, across ramips, mediatek, ipq40xx, ipq806x and
qualcommax. The release branch takes them as ordinary cherry-picks.

So do not spend a paragraph of a review questioning the premise of a
`[NN.NN] <target>: add support for <board>` PR. What decides such a PR is the usual
backport question — is the pick verbatim, and does everything the changed lines depend on
exist on that branch (see [[backport-check-changed-line-dependencies]] and
[[backport-trailer-names-merged-main-sha]]) — plus the *version gaps* the release branch
carries: an older kernel and an older bootloader package than `main`
([[dts-dir-move-not-on-25-12]], [[uboot-defconfig-verify-without-toolchain]]).

The `.github/llm-review-rules.md` requirement for the three commit-message sections
(hardware spec, flash instructions, MAC layout) explicitly does *not* apply to backports —
the message is the merged `main` one and is not the backport's to rewrite.
