---
name: mac80211-backports-stable-status-check
type: tooling
description: whether an upstream wifi fix is already in a release branch's backports tarball — 24.10 pins backports 6.12.96, 25.12 pins 6.18.55 (was 6.18.39 until 69c6eebf56, 2026-10-04), main 7.2; linux.git's `refs/remotes/stable/linux-X.Y.y` branches name AUTOSEL/requested picks before any tag, and rtw88's TX-report purge bypasses mac80211 status
learned: openwrt/openwrt#25299, 2026-09-29; 25.12 pin + rtw88 timeout patch updated on #25505, 2026-10-04
verified: git --git-dir=$HARNESS/linux.git for-each-ref --contains 55ca2a79ebd7 --format='%(refname)'  # stable/linux-6.18.y, v6.18.54
---

Backports pins, from `package/kernel/mac80211/Makefile` on each branch (re-checked 2026-10-04):
`openwrt-24.10` is `PKG_VERSION:=6.12.96`, `openwrt-25.12` is `6.18.55` (bumped from 6.18.39 by
`69c6eebf56`, 2026-10-04), and `main` is `PKG_SOURCE_VERSION:=7.2`. A "main is not affected"
claim therefore says nothing about 25.12. Check a fix against both release pins separately.
Re-run the pin check rather than trusting these numbers:
`for b in openwrt-24.10 openwrt-25.12 main; do git show upstream/$b:package/kernel/mac80211/Makefile | grep -m1 -E '^PKG_(SOURCE_)?VERSION:='; done`.

A version bump on a release branch puts every open backport that bumps mac80211's
`PKG_RELEASE` into conflict, because `PKG_RELEASE:=` sits on the line directly below
`PKG_VERSION:=` and git treats adjacent-line edits as a conflict. On #25505 a 3-way merge
onto the post-`69c6eebf56` head gave `CONFLICT (content)` in the Makefile, while the patch
file itself still applied `-F0` to 6.18.55. So check the PR's merge base against the branch
tip before calling a mac80211 backport mergeable. Green CI only proves the old base.

The mounted linux.git carries `refs/remotes/stable/linux-X.Y.y`. Those branches are
ahead of or level with the newest tag and contain the stable picks as
`[ Upstream commit <sha> ]` copies with *different* SHAs. `tag --contains <upstream-sha>`
misses them. Instead, run `git log --oneline --all --grep='<subject>'` and then
`for-each-ref --contains <copy>`. On #25299, a commit message saying "no Cc: stable, will not arrive"
was already contradicted by v6.18.54 (the author had requested the pick).

rtw88 behaviour on 6.12.96 that was verified while checking a commit message:
`rtw_tx_report_purge_timer()` drops frames with `skb_queue_purge()`, not
`ieee80211_free_txskb()`. A purged REQ_TX_STATUS frame therefore never reports to mac80211:
hostapd's client poll gets no status, and the `ack_status_frames` IDR entry leaks until
"Have pending ack frames!" appears at unregister. `ieee80211_probe_client()` sends a *QoS*
Null to WME stations.

rtw88 TX-report fixes and where they stand (2026-10-04):
- `55ca2a79ebd7` ("TX QOS Null data the same way as Null data") is in v6.18.54, so 25.12 has it
  since the 6.18.55 bump.
- The 500 → 2500 ms purge timeout for every non-PCIe device is rtw-next `7cde94dab0e7`
  (applied 2026-09-30, `Cc: stable`; not in linux.git yet). OpenWrt carries it as
  `patches/rtl/001-wifi-rtw88-TX-report-with-long-timeout-for-non-PCIE-devices.patch`
  (`main` `3ee349d4c6e4`).
- The 8723DU-only 2500 ms branch it replaces is `c80788f7c5ae` ("increase TX report timeout to
  fix race condition", v7.2-rc1). Its stable copies landed in v6.18.38, v6.12.95 and v6.6.144.
  `stable/linux-6.18.y` has no rtw88 change past v6.18.55 (checked 2026-10-04).
- The rtw-next version also drops `|| rtw_is_8723bs(rtwdev)`. That helper is absent from the
  6.18.55 and 7.2 tarballs, which is the one "adaptation" in the OpenWrt copy.
- Ping-Ke said the stable pick will conflict and he will send a separate one. When it reaches a
  6.18.y or 6.12.y, the local patch stops applying (`RTW_TX_PROBE_TIMEOUT` is renamed) and must be
  dropped in that bump.

**mt76 never comes from backports.** `package/kernel/mac80211` does not enable
mt76 (only `mt7601u`). The driver is built from `package/kernel/mt76`, a
separate git pin: 25.12 is at `39c960c3ada5` (2026-03-19). An upstream mt76 fix
listed in a mac80211 bump changelog therefore reaches nobody. Check the mt76 pin
with `gh api repos/openwrt/mt76/compare/<pin>...<sha>` instead. On #25516, 101
of 353 changelog entries were `wifi: mt76:`, and 87 of those were already on
`openwrt/mt76` master after the 25.12 pin. (Verified 2026-10-03: `grep -n mt76 package/kernel/mac80211/Makefile`
shows only mt7601u.) For the full per-commit audit against the pin, see [[mt76-stable-vs-mt76-repo-audit]].

The patch-apply check for mac80211 is to replay the Makefile's `Build/Patch` dir order over
`dl/backports-<ver>.tar.{zst,xz}` with `patch -F0`, which takes seconds. See
[[mac80211-patch-subdir-slots]], [[kernel-patch-apply-check-without-buildroot]] and [[mac80211-backports-bump-verification]].

Backports 6.12.96 compatibility rechecked on #25504 (2026-10-27): replaying all
190 patches in the 24.10 Makefile's `Build/Patch` order with `patch -p1 -F0`
succeeded. The non-PCIe timeout patch's code payload is byte-identical to
main commit `3ee349d4c6e`; the 6.12.96 rtw88 tree has no other references to
the replaced `RTW_TX_PROBE_TIMEOUT` macro after applying it. The updated
`7cde94dab0e7` header matches the commit returned by
`gh api repos/pkshih/rtw/commits/7cde94dab0e74434ccc0a387d7ad373fb3becda0`.
