---
name: mac80211-backports-bump-verification
type: tooling
description: A `package/kernel/mac80211` backports bump can be settled offline in minutes. Check provenance against linux.git (the `versions` file, then compare old and new tarballs per file), replay the series in `Build/Patch` order with `patch -F0`, regenerate each refreshed patch with `diff -up` for byte-exactness, and run two absorbed-patch sweeps. CI compiles every kmod on x86/64 and malta/be but no AHB/SoC objects.
learned: openwrt/openwrt#25516 (25.12, 6.18.39 → 6.18.54, then 6.18.55 in round 2), 2026-10-03
verified: grep -n 'PatchDir' package/kernel/mac80211/Makefile   # build subsys ath ath5k ath9k ath10k ath11k ath12k rt2x00 mt7601u mwl brcm rtl
---

**Provenance does not depend on the host.** The tarball's top-level
`versions` file names both inputs:

- `BACKPORTED_KERNEL_VERSION="v6.18.54-0-g1b357ecb32139"`: check it with
  `git --git-dir=$LINUX_GIT rev-parse v6.18.54^{commit}`.
- `BACKPORTS_VERSION`: the generator commit. Resolve it with
  `gh api repos/openwrt/backports/commits/<sha>`. A 422 means it is
  unpublished.

To prove the content, take the file list of `drivers net include/linux include/net include/uapi`
from each tarball and `git archive` those paths at the matching tag. Then diff
each archive against its tarball. For every file that backports rewrote, md5
the `^[-+]` lines of `diff -u upstream tarball` and compare old against new.

For 6.18.39 → 6.18.55 (the official release), 518 of 524 rewritten files had
identical rewrite hunks. The other 6 were new `CONFIG_`→`CPTCFG_` symbols or an
upstream Kconfig change.

The locally built 6.18.54 tarball also showed Coccinelle whitespace drift in 16
files (`(pdev) {` → `(pdev){` in the generated `bp_*_remove` wrappers). The
official release workflow's output does not have that drift. Whitespace-only
drift in exactly those wrappers is therefore a tell that a tarball was not built
by `openwrt/backports` CI.

Then compare the compat layer directory by directory:
`for d in backport-include compat scripts; do diff -rq old/$d new/$d; done`.

**Do not use `diff -r -x drivers -x net -x include`.** `-x` matches basenames
at any depth, so `-x net` silently drops `backport-include/net/`. That command
once reported "byte-identical" while `backport-include/net/netlink.h` had
gained the `nlmsg_for_each_attr_type` fallback.

Any "Only in" file must also be added or removed by the stable range itself.
For a bump whose stable range has no wireless commits (v6.18.54..v6.18.55 has
none), the tarballs can still differ in non-wireless files backports copies,
such as `drivers/net/usb/cdc_mbim.c`. OpenWrt builds that from `$(LINUX_DIR)`,
so it is inert.

**Replay.** Copy the old tarball and the base series as a control. Run in the
Makefile's `Build/Patch` order (not alphabetical) under `LC_ALL=C`, with
`patch -p1 -F0` and no `-s`. Base patches on the new tarball are the positive
control: there they gave 93 offsets plus "Reversed" for the absorbed patch.

**Byte-exact refresh.** Replay the series up to each changed patch, snapshot
the files its `---`/`+++` pairs name, apply it, then
`diff -up --label a/<p> --label b/<p>`. Compare the result with the patch text
from its first `--- ` line. A tampered hunk header must show up as a DIFF.

**Absorbed-patch sweeps.** Run both, and treat the dropped patch as their
positive control:

- `Subject:` (strip `[PATCH …]` and `wifi: `, lowercase) against
  `git log --format=%s A..B -- drivers/net/wireless/ net/mac80211/ net/wireless/ 'include/linux/ieee80211*'`.
- For every `+` line longer than 25 characters, test whether it is present in
  pristine new versus pristine old. The absorbed `ath9k/341` scored 14 of 15
  against 0 of 15.

That `git log` pathspec is also exactly the changelog Hauke pastes into bump
PRs (353 of 353 on #25516).

**Packaging deltas.** Run `grep -rhoE 'obj-\$\(CPTCFG_[A-Z0-9_]+\)\s*\+=\s*[a-z0-9_-]+\.o' --include=Makefile`
on both tarballs to see whether a new `.ko` needs a `FILES` entry. Also diff the
`config` symbols in `Kconfig*` files. In 6.18.54, `michael_mic()` moved from
mac80211 into cfg80211 (`EXPORT_SYMBOL_GPL`), but ath11k and ath12k still call
`crypto_alloc_shash("michael_mic")`. Their `+kmod-crypto-michael-mic` in
`ath.mk` is therefore still needed.

**CI coverage.** The core-packages workflow runs "Configure all kernel
modules" + `KERNEL_WERROR` + "Build Kernel Kmods" on x86/64 and malta/be. That
compiles every PCI/USB/SDIO wifi kmod, plus mt76 and ath10k-ct built against
the new backports headers. It never compiles target-only objects: ath9k AHB
(ath79), ath10k/ath11k AHB (ipq40xx/qualcommax) and rt2800soc (ramips).

**Repo layout (CORRECTED 2026-10-03, round 2 of #25516).** `openwrt/backports`
now has `main` (7.2), `openwrt-24.10` and `openwrt-25.12`.

- `openwrt-25.12` is `614e5ed` (the v6.18.39 generator, an ancestor of `main`)
  plus three commits: a copy-list entry for `ieee80211-uhr.h`, the
  `nlmsg_for_each_attr_type` compat helper, and a patch refresh.
- Its tip `0c0df207611e` is tag `backports-v6.18.55`.
- The release asset `backports-<ver>.tar.zst` carries a GitHub `digest` field,
  which equals `PKG_HASH` without a download:
  `gh api repos/openwrt/backports/releases`.
- Provenance check: `BACKPORTS_VERSION` in the tarball's `versions` must equal
  the release tag's SHA, via
  `gh api repos/openwrt/backports/git/matching-refs/tags/backports-v<ver>`.

See also [[mac80211-backports-stable-status-check]], [[mac80211-patch-subdir-slots]],
[[quilt-refresh-hunk-header-context]], [[kernel-is-enabled-wireless-guard-dead]].
