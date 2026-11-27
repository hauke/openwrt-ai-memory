---
name: fw4-soft-offload-flowtable-lists-bridge-not-ports
type: subsystem
description: fw4 software offload puts only each interface's top-level `device` (`br-lan`, `wan`) into `flowtable ft`, never bridge ports; upstream 871df5007eda (v7.2) refuses a flow whose discovered device is not registered, so backporting it — or any kernel ≥ 7.2 — leaves every bridged LAN/Wi-Fi flow unoffloaded under fw4 soft offload (QEMU A/B on 6.18.55)
learned: openwrt/openwrt#25679, 2026-10-12
verified: git -C $HARNESS/repos/firewall4 show $(sed -n 's/^PKG_SOURCE_VERSION:=//p' package/network/config/firewall4/Makefile):root/usr/share/ucode/fw4.uc | sed -n '/resolve_offload_devices: function/,/^\t},/p'
---

**fw4 side.** `resolve_offload_devices()` (fw4.uc:540 at the pin `b6e5157527`) falls back to
`zone.related_physdevs` whenever `flow_offloading_hw` is off or `nft_try_hw_offload()` fails.
That is netifd's `ifc.device` (fw4.uc:622): `br-lan`, `wan`, the PPPoE underlay, `br-lan.10`
for a VLAN interface. Only `resolve_hw_offload_devices()` walks `/sys/class/net/<dev>/lower_*`
down to the ports (and to any `phy*-ap*` that is in the bridge at reload time). This is
deliberate since firewall4 `e00958884416` (2024-03, "do not add physical devices for soft
offload", Fixes openwrt#13410: radios in the soft flowtable broke Wi-Fi roaming).

**Kernel side.** Forward-path discovery from `br-lan` goes through `br_fill_forward_path()` to
the FDB port. `indev` is therefore the port (DSA user port, veth, eth). Through a VLAN upper
over DSA it is the DSA port. With 3ae37eafd366 a Wi-Fi client ends at the radio netdev
(`DEV_PATH_IEEE80211`).

- **Before 871df5007eda.** When `indev` was not in the flowtable, `nft_dev_forward_path()`
  returned early. The flow stayed `XMIT_NEIGH` on the route device, which is what fw4 soft
  offload has always run on.
- **871df5007eda.** It makes that case `-ENOENT`, which agrees with upstream's
  `nf_flowtable.rst` ("add your bridge ports … to your flowtable").
- **df1705f289ba.** It later moves the check into `nft_dev_path_info()` with the same meaning.

**Measured** (#25679): x86_64 v6.18.55 with the full generic series, `main` vs the 871df5007eda
backport, run in QEMU with fw4's flowtable and rule shape and UDP WAN→LAN. See
[[kernel-runtime-ab-test-x86-qemu]] for the harness.

- `devices = { br-lan, wan }`: `main` offloads, the backport does not.
- `{ lan1, wan }`: both offload.

**Consequences.**

- Any backport of 871df5007eda, and the first OpenWrt kernel ≥ 7.2, needs one of two things:
  fw4 registering lower devices in soft mode (which reopens #13410), or an OpenWrt hack that
  keeps unregistered-`indev` flows as NEIGH.
- Offload tests from targets without working in-tree HW flow offload (x86, qualcommax/ipq807x,
  …) use the soft list. Ask for `nft list flowtable inet fw4 ft` and
  `grep OFFLOAD /proc/net/nf_conntrack` in both arms. A roaming or "no stall" test passes
  trivially when nothing is offloaded.
- `xt_FLOWOFFLOAD` (fw3) is not affected by the membership check: it registers its hooks on the
  discovered `indev` itself.

See [[flowtable-xmit-consolidation-6-18-45]] and [[dsa-untag-vlan-aware-pvid-vs-flowtable]].
