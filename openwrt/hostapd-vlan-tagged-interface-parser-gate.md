---
name: hostapd-vlan-tagged-interface-parser-gate
type: subsystem
description: basic and mini hostapd reject vlan_tagged_interface but accept vlan_no_bridge and vlan_naming
learned: openwrt/openwrt#26815, 2026-11-22
---

At hostapd pin `831364bf`, the `vlan_tagged_interface` branch of
`hostapd/config_file.c` is guarded by `CONFIG_FULL_DYNAMIC_VLAN`. The
OpenWrt basic and mini configs leave it off and compile the general VLAN
parser. `vlan_naming` and patch 710's `vlan_no_bridge` use the general
VLAN guard, so they are accepted. The OpenWrt full config enables the
full dynamic VLAN parser and also serves mesh builds via
`CONFIG_VARIANT:=full`.

A host build at the pin with `CONFIG_DRIVER_NONE=y` and patch 710 accepts
`vlan_naming=1` and `vlan_no_bridge=1`. Adding
`vlan_tagged_interface=eth0` causes a fatal `unknown configuration item`
error when `CONFIG_FULL_DYNAMIC_VLAN` is disabled, even with
`dynamic_vlan=0` and `vlan_no_bridge=1`.
