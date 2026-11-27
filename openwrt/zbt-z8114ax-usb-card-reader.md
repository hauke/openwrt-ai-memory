---
name: zbt-z8114ax-usb-card-reader
type: device
description: ZBT-Z8114AX-DS MicroSD is exposed through USB storage, so disabling the SoC MMC controller does not disable the card slot
learned: openwrt/openwrt#26016, 2026-11-22
verified: fetched the linked bootlog.txt and checked usb-storage 1-1.2:1.0, scsi host0, and sda with 32358400 sectors
---

The ZBT-Z8114AX-DS posted OpenWrt 6.18.60 boot log records a high-speed
USB device at `1-1.2`, bound by `usb-storage`, followed by `scsi host0`
and a removable `sda` disk with 32,358,400 512-byte sectors (16.6 GB).
This supports a USB card-reader path independent of the SoC MMC node.
The reviewed profile includes `kmod-usb-storage` and enables xHCI.

Evidence: https://raw.githubusercontent.com/vigilante-1337/zbtlink-zbt-z8114ax-ds_bootlog/refs/heads/main/bootlog.txt
(lines 398–407 when fetched 2026-11-22). The log is from an author's
self-built image, not an independently reproduced hardware test.
