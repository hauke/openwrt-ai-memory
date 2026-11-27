---
name: mac80211-ibss-gcd-check-removed
type: subsystem
description: OpenWrt's mac80211 `220-allow-ibss-mixed.patch` deletes cfg80211's "ADHOC + beacon_int_min_gcd → -EINVAL" registration check, so an upstream driver fix motivated by that -EINVAL is a no-op in OpenWrt; dropping `beacon_int_min_gcd` from a global combination then only forbids different beacon intervals across the wiphy
learned: openwrt/openwrt#25567 (mt76 patch 0160), 2026-10-06
verified: git show upstream/openwrt-25.12:package/kernel/mac80211/patches/subsys/220-allow-ibss-mixed.patch | grep -c beacon_int_min_gcd   # 2; same file on main
---

`package/kernel/mac80211/patches/subsys/220-allow-ibss-mixed.patch` (Hauke, 2020,
for ath10k-ct) removes this block from `wiphy_verify_iface_combinations()` in
`net/wireless/core.c`:

```
if (WARN_ON(types & BIT(NL80211_IFTYPE_ADHOC) && c->beacon_int_min_gcd))
        return -EINVAL;
```

The patch is on both `openwrt-25.12` and `main`. A driver advertising ADHOC together
with `beacon_int_min_gcd` therefore registers fine in OpenWrt. An upstream commit
whose reason is "driver fails to register with -22" from this check fixes nothing
here. Example: mt76 `4df22710a77d` / mt76 `3ad249ed`, "mt7996: remove
beacon_int_min_gcd from ADHOC interface combinations". Read such a commit for its
remaining side effect instead.

What removing `beacon_int_min_gcd` does (v6.18.55 code):

- mac80211 checks AP, mesh and chanctx starts with
  `ieee80211_check_combinations(…, radio_idx = -1)` (`chan.c:1922`, `iface.c:417`,
  `cfg.c`). That means the **global** `wiphy->iface_combinations`, never the per-radio
  ones.
- With `radio_idx = -1`, `cfg80211_calculate_bi_data()` takes the beacon intervals of
  all non-MLO wdevs on the wiphy.
- `cfg80211_iter_combinations()` skips a combination with gcd 0 whenever
  `beacon_int_different` is set (`util.c:2554`). With only one combination, the result
  is `-EBUSY`.

So on a single-wiphy multi-radio device (mt7996/mt7992 in the current mt76 pins),
radios whose `beacon_int` differ can no longer start non-MLO APs at the same time. The
default `beacon_int` of 100 everywhere is unaffected.

To check a driver's combinations, read its `iface_combinations` assignment. mt7996
sets `wiphy->iface_combinations` to `if_comb_global` or `if_comb_global_7992`
(`mt7996/init.c`). The per-radio `if_comb` keeps its gcd.

See also [[mt76-stable-vs-mt76-repo-audit]], [[mac80211-backports-stable-status-check]].
