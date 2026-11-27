---
name: dsa-untag-vlan-aware-pvid-vs-flowtable
type: subsystem
description: `ds->untag_vlan_aware_bridge_pvid` (mt7530 since 4cb3cd670b2a/v7.1) strips the PVID hwaccel tag in `dsa_switch_rcv()` before the netdev ingress hook, while nf_flowtable's `DEV_PATH_BR_VLAN_UNTAG_HW` tuples expect it, so the LAN→WAN software fastpath misses; an upstream RFC revert is pending; plus the map of Daniel Golle's mt7530 v7.1 series (which parts are in stable, which never merged)
learned: openwrt/openwrt#25247, 2026-10-08
verified: git --git-dir=$HARNESS/linux.git show origin/master:drivers/net/dsa/mt7530.c | grep -c untag_vlan_aware_bridge_pvid   # 2 = revert not applied (2026-10-08, v7.3-rc6-81)
---

**The mechanism.** Read at v6.18.55; the same code is in mainline. It applies to any
DSA driver that sets the flag: mt7530, b53 and felix on 6.18.

1. A bridge VLAN offloaded by a switchdev driver gets `BR_VLFLAG_ADDED_BY_SWITCHDEV`.
   For an egress-untagged port, `br_vlan_fill_forward_path_mode()`
   (`net/bridge/br_vlan.c:1494`) then returns `DEV_PATH_BR_VLAN_UNTAG_HW`.
   Since `96450df197bd` (v7.1) that applies only to native ports, not foreign ones
   such as wlan bridged with DSA ports.
2. `nft_dev_path_info()` (`net/netfilter/nf_flow_table_path.c:137`) sets
   `ingress_vlans`. The tuple for traffic arriving on the DSA user port then
   carries `encap[0] = PVID` with `in_vlan_ingress`.
3. With the flag set, `dsa_switch_rcv()` (`net/dsa/tag.c:110`) calls
   `dsa_software_untag_vlan_aware_bridge()` (`net/dsa/tag.h:58-74`). That function
   runs `__vlan_hwaccel_clear_tag()` when VID == PVID, before `gro_cells_receive()`
   and therefore before the ingress hook. This happens on both the tagger path and
   the `METADATA_HW_PORT_MUX` path.
4. `nf_flow_tuple_encap()` (`nf_flow_table_ip.c:152`) builds the lookup tuple
   without the encap, so the lookup misses.

The client→WAN direction falls back to the slow path, and the reply direction
(WAN ingress) is unaffected. It only matters with firewall4 `flow_offloading`
enabled, which is off by default (`fw4.uc` `resolve_offload_devices()`), and a
VLAN-filtering bridge. PPE hardware offload was not analysed.

**Upstream status as of 2026-10-08.** Eric Woudstra posted `[RFC PATCH net v1] Revert
"net: dsa: mt7530: untag VLAN-aware bridge PVID"` on 2026-07-07: netdevbpf patchwork
14669008, `<20260707073826.919541-1-ericwouds@gmail.com>`. The thread has no
replies and the revert is not applied. Re-run the `verified:` line before
citing this. If it prints 0, the revert landed, and OpenWrt's backport of
`4cb3cd670b2a` should go.

**The series map.** Daniel Golle's `[PATCH net v2 0/5] net: dsa: mt7530: assorted
fixes` was posted 2026-05-14, and Paolo Abeni applied it to net on 2026-05-19.

| part | mainline | 6.18.y | 6.12.y |
|---|---|---|---|
| 1/5 FDB aging | `e824e40d0e84` | `89bed786f231` | `eb13c943cb94` |
| 2/5 trapped link-local VLAN tags | `3ac85bcfd404` | `f71fc35b5e45` | `069284934645` |
| 3/5 CPU port VLAN reset | `2c4c76cacc9d` | — | — |
| 4/5 clear flood flags | never merged (changes-requested: `dsa_port_clear_brport_flags()` re-sets the flags) | — | — |
| 5/5 untag VLAN-aware PVID | `4cb3cd670b2a` | — | — |

Both 3/5 and 5/5 first appear in v7.1-rc5. They apply to v6.18.55 with offset −68
and to v6.12.112 with offsets −213/−93. 7.0.y does not carry them either. Proposed
for OpenWrt main as `backport-6.18/721-01`/`721-02` in #25247.

Check a stable pick by subject, not by SHA:
`git log --oneline --fixed-strings --grep='<subject>' stable/linux-6.18.y`.

**Kernel-bump trap.** `2c4c76cacc9d` *moves* `mt7530_vlan_cmd()` and
`mt7530_setup_vlan0()` above `mt7530_port_set_vlan_unaware()`. `ed9adac35b8f`
("error out on failed reads in ATC/VTCR command polling", v7.2) edits
`mt7530_vlan_cmd()` and is already in `linux-7.1.y` as `f3fc89593ef7`. If 6.18.y
picks it up, the moving backport's removal hunk will no longer apply. That needs a
manual rebase, not a plain refresh.

**Scope on main as of 2026-10-08.** Every target with `CONFIG_NET_DSA_MT7530=y` is on
6.18: mediatek ×4, ramips/mt7621, airoha an7581/an7583, econet/en7528 and
rockchip/armv8. No 6.12 config sets it, so a 6.18-only mt7530 backport is complete
for main. MT7988, EN7581 and AN7583 go through `mt7531_setup_common()`, so a flag
set there covers them too. `mt7988_setup()` returns it at mt7530.c:3287 in 6.18.55.

See [[flowtable-xmit-consolidation-6-18-45]] for the other 6.18 flowtable
forward-path hole, and [[linux-git-origin-master-not-local-master]] for reading lore
threads from the sandbox.
