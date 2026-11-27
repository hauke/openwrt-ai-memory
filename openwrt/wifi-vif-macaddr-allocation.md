---
name: wifi-vif-macaddr-allocation
type: subsystem
description: the three VIF MAC schemes in common.uc vary only octet 0 bits 2-6, octet 5, or octets 1-5, so mt76's own `|0x02 ^ BIT(7)` fallback is the only phy address out of reach of all of them — and `macaddr_setbit_la` on a phy is always a collision
learned: openwrt/openwrt#24623, 2026-08-29
verified: sed -n '202,280p' package/network/config/wifi-scripts/files/usr/share/hostap/common.uc
---

`macaddr_generate` in `package/network/config/wifi-scripts/files/usr/share/hostap/common.uc`
picks one of three schemes and each varies a known, narrow part of the address:

| scheme | code | varies |
|---|---|---|
| `b1` | `addr[0] \|= 2; addr[0] ^= idx << 2` | octet 0, **bits 2-6 only** (`macaddr_next` loops `idx` 0..31) |
| `b5` | `addr[0] \|= 2; addr[5] ^= idx` | octet 5; octet 0 only gains the LA bit |
| `add` | `for (let i = 5; i > 0; i--) addr[i] += idx` | octets 1-5; **octet 0 is never touched** |

Selection: `mbssid` (a plain UCI option passed straight through by `mac80211.sh`) forces `b5`;
`idx < num_global_macaddr` forces `add`; otherwise `mask[0] > 0` picks `b1`. The mask is the phy's
`address_mask` sysfs file, and an all-zero one is promoted to `ff:ff:ff:ff:ff:ff` first — mt7915/mt7996
set neither `wiphy->addresses` nor `wiphy->addr_mask` (only `mt792x_core.c` and `mt76x02_util.c` do),
so on mt76 boards the default is always `b1`.

Two consequences worth carrying into any `11_fix_wifi_mac` review:

- **`macaddr_setbit_la $base` on a phy is by construction a collision.** It yields `base | 0x02`,
  which is exactly what `b1` hands VIF `idx = 1` on the *other* phy (`if (!(addr[0] & 2)) idx--`
  makes idx 1 the zero-XOR case). Any "shift the last octet" alternative — `macaddr_add $base 1/2`,
  `get_mac_label` — is likewise reachable by `b5` at some `idx`, since `addr[5] ^= idx` covers the
  whole low-5-bit neighbourhood of `base[5]`.
- **Bit 7 of octet 0 is the one bit no scheme reaches**, which is why mt76's own fallback
  (`macaddr[0] |= 2; macaddr[0] ^= BIT(7)` in `mt7915_register_ext_phy()`) is collision-free in both
  directions, against the base and against the ethernet MACs, whose octet 0 is unchanged.

`macaddr_setbit`'s bit numbering is 1-based from the MSB of octet 0 (`| 2**(48-bit)`), so
`macaddr_setbit_la` = `macaddr_setbit $1 7` = `octet0 |= 0x02`. There is no XOR helper in
`system.sh`; the in-tree idiom for touching octet 0 alone is
`printf "%02x:%s" $(( ... )) "${addr#*:}"`, as `macaddr_unsetbit_mc` does.

**Read the driver from the mt76 package, not from linux.git.** mt7915/mt7996 come from
`package/kernel/mt76` at a pinned `PKG_SOURCE_VERSION`; the matching `mt76-*.tar.zst` is in the
download cache. The kernel tree's copy can differ (e.g. an `is_mt7986()` branch on the
`MT_EE_MAC_ADDR2` read that the packaged version does not have). `MT_EE_MAC_ADDR = 0x004`,
`MT_EE_MAC_ADDR2 = 0x00a` in `mt7915/eeprom.h`; a board whose DTS consumes the `0xa` cell as an
ethernet/label MAC therefore *cannot* simply drop its `11_fix_wifi_mac` override — mt76 would hand
phy1 that wired address verbatim.

Two related false positives:

- **A newline-less 17-byte write to `/sys/class/ieee80211/phyN/macaddress` is fine.**
  `macaddress_store` (OpenWrt's `subsys/120-cfg80211_allow_perm_addr_change.patch`) rejects only when
  `buf[17]` is non-zero and not `'\n'`, and kernfs NUL-terminates every write buffer
  (`buf[len] = '\0'` in `kernfs_fop_write_iter`, both the kmalloc and prealloc paths).
- **Changing a phy's MAC does not break existing `/etc/config/wireless`.** `wifi detect`
  (`lib/wifi/mac80211.uc`) writes `option path`, never `option macaddr`, and `find_phy` in
  `mac80211.sh` tries `phy` then `path` before its MAC-matching fallback. The only user-visible
  effect is the BSSID moving.

**Multi-radio phys (one wiphy, several `radio` indices — ath12k QCN6274 5+6 GHz):** with no
`macaddr_base` and a phy whose `addresses` file holds a single entry (ath12k sets neither
`wiphy->addresses` nor `addr_mask`; cfg80211 then prints just `perm_addr`), radio 1 takes the
`idx += radio_idx * 16` branch, `use_global` is false (16 >= `num_global` 1), and the all-ones mask picks
**`b1`** — so radio 1's first BSS is `(o0 | 0x02) ^ 0x3c` on octet 0, *not* base+16 via `add`. A commit
message claiming "second radio = base + 16/19" is wrong unless `num_global_macaddr` (board.json
`mac_count`) is raised or `addresses` lists per-radio entries. (learned openwrt/openwrt#25470, 2026-09-30;
`grep -rn 'n_addresses\|addr_mask' drivers/net/wireless/ath/ath12k/` in backports-7.2 → nothing)

See also [[wifi-scripts-ucode-config-flow]], [[mt76-mcu-skb-panic-not-kernel]].
