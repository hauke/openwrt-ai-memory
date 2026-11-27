---
name: openwrt-squashfs-rootfs-padding
type: false-positive
description: OpenWrt's shared SquashFS rootfs recipe passes -nopad
learned: openwrt/firmware-utils#88, 2026-11-22
verified: >-
  rg -n -A3 '^define Image/mkfs/squashfs-common' /home/hauke/openwrt/openwrt-harness/harness/repos/openwrt/include/image.mk
---

OpenWrt's `Image/mkfs/squashfs-common` runs the staged `mksquashfs4`
with `-nopad -noappend -root-owned`. A small fixture generated with that
option had a 249-byte file and `bytes_used == 249`; omitting `-nopad`
yielded a 4096-byte file with the same `bytes_used` value. The default
padding of a standalone SquashFS build is therefore a different input from
the rootfs produced by the shared OpenWrt image rule.
