---
name: hostapd-vlan-bridge-ownership
type: subsystem
description: full hostapd bridges named VLAN entries even with dynamic_vlan=0, and vlan_no_bridge also suppresses explicit per-entry bridges
learned: openwrt/openwrt#26815, 2026-11-22
---

Full hostapd initializes non-wildcard `vlan_file` entries even with
`dynamic_vlan=0`. At the OpenWrt hostapd pin `831364bf`, `vlan_init()` in
`src/ap/vlan_init.c` calls `vlan_dynamic_add()` unconditionally. This calls
`vlan_newlink()` for every named VLAN with `CONFIG_FULL_DYNAMIC_VLAN`. The
`dynamic_vlan` setting affects wildcard generation and RADIUS assignment.

OpenWrt patch `710-vlan_no_bridge.patch` makes `vlan_newlink()` bring the
interface up and skip bridging when the BSS-wide `vlan_no_bridge` flag is set.
The flag also bypasses the explicit bridge in the third column of a custom
`vlan_file`, and the main-BSS bridge path for a per-station vif without a
VLAN ID. The ucode Wi-Fi generator sends netifd the interface names it derives
from `wifi-vlan` sections. A custom file's entries alone do not register
ports with netifd.

Runtime check at the pin used a host build with patch 710, a netns, a
precreated `netkit` Ethernet pair in L2 mode as the VLAN port, and
`driver=none` with the test build's driver-none guard on `vlan_init()`
removed. With `dynamic_vlan=0`, the named port joined `brvlan40` by default
or `br-custom` when the VLAN file specified it. With `vlan_no_bridge=1`,
the port came up without a master in both cases. This isolates hostapd's
bridge handling from radio and netifd behavior.
