---
name: openwrt-24-10-kernel-6-6-bump-facts
type: convention
description: openwrt-24.10 6.6 point-release bumps — no llm-review-rules.md on the base, bump commits never carry `(cherry picked from …)` (bot "critical" is a false positive), CI's matrix skips airoha/uml/archs38/siflower, bcm27xx 950-0040 carries a standing +4 offset, 6.6.157 removed `usb_driver.drvwrap` (in-tree users: brcmfmac 220 + rtl8812au-ct only), 6.6.158 made `init_dummy_netdev()` void (only caller layerscape 701 ignores it), rpi-6.6.y is frozen at .78 (no bcm27xx oracle), and the mt76 pin must be fetched via `gh api …/tarball/<sha>`
learned: openwrt/openwrt#25360 (6.6.156→.157), 2026-09-26; #25601 (.157→.159), 2026-10-22
verified: git log -8 --format='%h %s' --grep='^kernel: bump 6.6' upstream/openwrt-24.10 | while read h s; do git log -1 --format=%B $h | grep -c 'cherry picked'; done   # all 0
---

Facts about reviewing a `kernel: bump 6.6 to 6.6.N` PR against `openwrt-24.10`:

- **No `.github/llm-review-rules.md` on `openwrt-24.10`**, so judge the commit messages
  against branch precedent.
- **Bump commits carry no `(cherry picked from …)` line.** A 6.6 bump has no `main`
  counterpart. 6.6.148–6.6.156 were all merged without it, by Jonas Jelonek and Hauke
  Mehrtens, so the formality bot's CRITICAL "must contain cherry-picked" on the bump
  commit is a false positive. An accompanying package fix adapted from `main` is a
  different case: ask for a reference to the `main` SHA.
- **All 43 targets are on 6.6.** `tegra` writes `KERNEL_PATCHVER := 6.6` with spaces.
  There are 36 `patches-6.6` dirs. The CI matrix had 39 `Check Kernel patches` jobs, with
  **airoha, uml, archs38 and siflower absent** (archs38 and siflower are
  `source-only`/`broken`). Only a local replay covers those four.
- **Standing offset:** `bcm27xx/patches-6.6/950-0040-BCM2708-Add-core-Device-Tree-support.patch`
  hunk #2 applies at `offset 4 lines` on the base branch against v6.6.156 as well as on
  .157. It predates any bump, so don't attribute it to the PR. Re-check with the control
  run.
- **Standing staleness in rtl8812au-ct (base only):** 24.10's `099-…` and `100-api_update.patch`
  applied with `offset 13` against the cached `9b2b203a` tarball. #25360 refreshed
  them, so a +13 hunk-number change there is a fix, not the result of an inserted patch.
- **6.6.157 backported 85c8cb5c0be4** (the upstream 49a78b05d5ca, "USB: core: Use
  device_driver directly in struct usb_driver…"). It came in as the Stable-dep-of
  ef8154d8b52d. `usb_driver.drvwrap` is gone, so the member is now `usb_driver.driver`. The
  only in-tree users are `package/kernel/mac80211/patches/build/220-brcmfmac_usb_driver_backport.patch`
  (guard `LINUX_VERSION_IS_GEQ(6,6,157)`) and `package/kernel/rtl8812au-ct`. `backports-6.12.96`
  and mt76 `eb567bc7` contain no `drvwrap`. Use `grep -rn drvwrap package target/linux`
  to re-check.
- **6.6.157 also changed `ubi_attach_mtd_dev()`:** 3f617214c81a added a 6th argument,
  `need_resv_pool`. Its only out-of-tree callers are `backport-6.6/404-…attach-from-device-tree`
  and `pending-6.6/490-…auto-attach…`, and passing `false` matches the upstream default.

Re-checked on #25601 (6.6.157→.159, 2026-10-22): there were still exactly 39 `Check Kernel patches`
jobs with the same four targets missing, the 950-0040 `offset 4 lines` was unchanged at .158 and
.159, and none of the last 12 6.6 bumps carries a cherry-pick line.

- **6.6.158 (1184 commits) changed dummy netdevs.** It took mainline `alloc_netdev_dummy()` (stable
  `34c6214d0df4`), so `generic/backport-6.6/700-v6.10-net-create-a-dummy-net_device-allocator.patch`
  is gone. Alongside it came `9767e5750473`, which changed `init_dummy_netdev()` from `int` to
  **`void`**. The only other in-tree caller is `layerscape/patches-6.6/701-…fsl_ppfe…`, and it ignores
  the return value. backports-6.12.96 and mt76 `eb567bc7` call only `alloc_netdev_dummy()`, which
  backports routes through `LINUX_BACKPORT()` under `< 6.11`, so they are unaffected.
  `mtk_eth_soc` now holds `eth->dummy_dev` as a pointer, and `pending-6.6/702` must use `->`.
  Its payload equals 25.12's `pending-6.12/702`.
- **bcm27xx has no external oracle on 6.6.** `raspberrypi/linux` `rpi-6.6.y` stopped at
  `SUBLEVEL = 78` (last commit 2025-03-26), so the `rpi-<X.Y>.y` cmp trick in
  [[kernel-bump-semantic-overlap-audit]] does not work for 24.10.
- **The 24.10 mt76 pin `eb567bc7` is not in `/home/hauke/openwrt/dl`**, which only has 2026 snapshots.
  `gh api repos/openwrt/mt76/tarball/eb567bc7f9b692bbf1ddfe31dd740861c58ec85b > mt76.tgz` fetches it
  in seconds.
- **CI coverage for out-of-tree kmods:** only the x86/64 and malta/be package jobs compile mac80211 and mt76
  against the new 6.6 kernel. Target-only kmods (lantiq, SoC WMAC paths) are never built by CI.

- **6.6.160 ships the Hisense/HSGQ SFP quirk** (stable `5a2b9cc53719` = mainline `95aca8602ef7`). In
  that bump `backport-6.6/785-04` hunk 3 and `hack-6.6/790` fail at `-F0`, and a merged `785-06` (#25592)
  has to be deleted. `790` has been dead since 6.6.36 and is better dropped than refreshed. See
  [[sfp-quirk-fixups-and-patch-followers]] (checked 2026-10-22).

The whole-series replay recipe in [[kernel-patch-apply-check-without-buildroot]] works
unchanged for 6.6. The mounted linux.git had v6.6.157, so no fetch was needed. See also
[[kernel-bump-semantic-overlap-audit]] and [[ci-builds-one-subtarget-per-target]].
