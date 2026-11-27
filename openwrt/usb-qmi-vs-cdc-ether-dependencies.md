---
name: usb-qmi-vs-cdc-ether-dependencies
type: subsystem
description: usb-net-qmi-wwan does not select cdc_ether; ECM modem support needs the separate usb-net-cdc-ether package
learned: openwrt/openwrt#26016, 2026-11-01
verified: sed -n '1217,1236p;1414,1426p;1461,1473p' package/kernel/linux/modules/usb.mk
---

`kmod-usb-net-qmi-wwan` depends on `kmod-usb-net` and `kmod-usb-wdm`.
`kmod-usb-net` supplies `usbnet.ko` and depends on MII and USB support;
it does not supply `cdc_ether.ko`. The latter is packaged separately as
`kmod-usb-net-cdc-ether` (`CONFIG_USB_NET_CDCETHER`). Likewise,
`kmod-usb-serial-option` selects USB serial WWAN support, not CDC Ethernet.
Thus a profile with QMI and serial-option support does not by that fact
support a modem configured for CDC ECM. The actual modem composition still
needs hardware evidence; a netdev name such as `usb0` alone does not prove
which driver bound it.

Default modem operation can still be independent of that missing USB driver:
on ZBT-Z8114AX-DS the DTS labels switch port 4 `wwan` and board defaults put
`eth1 wwan` in WAN. The posted boot log shows `wwan` entering `br-wan` and
forwarding. Thus absence of CDC ECM support alone does not establish loss of
the default modem data path. Verified against d99db5bfff and the linked boot
log on 2026-11-22; the author's explanation is in discussion_r4435372890.
