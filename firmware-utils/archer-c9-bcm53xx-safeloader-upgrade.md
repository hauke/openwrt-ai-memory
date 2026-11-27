---
name: archer-c9-bcm53xx-safeloader-upgrade
type: subsystem
description: Archer C9 v1 bcm53xx sysupgrade consumes the factory-format SafeLoader image and leaves the on-flash table in place
learned: openwrt/firmware-utils#90, 2026-11-22
verified: >-
  git -C /home/hauke/openwrt/openwrt-harness/harness/repos/openwrt
  show 0ac151eb8:target/linux/bcm53xx/base-files/lib/upgrade/platform.sh
  | sed -n '/^platform_img_from_safeloader()/,/^}/p; /PART_NAME=os-image/,+2p'
---

The bcm53xx Archer C9 v1 recipe calls `tplink-safeloader` in factory mode
after wrapping the kernel with `trx`. Its `.bin` has a `partition-table`
payload. The bcm53xx SafeLoader sysupgrade code extracts only
`os-image` and `file-system` and writes against the current MTD layout. The
Linux 6.18.64 Archer C9 v1 DTS selects the SafeLoader parser with table
offset `0xe50000`. The `-S` option emits a raw image with payload offsets
relative to the start of the kernel partition.

[OpenWrt recipe](https://github.com/openwrt/openwrt/blob/0ac151eb8d91b7b7649cfcbf59c6bee6e1af387c/target/linux/bcm53xx/image/Makefile#L24) · [Linux DTS](https://github.com/gregkh/linux/blob/fd7cfd39c88596fec816639ad83cbf3e9d316372/arch/arm/boot/dts/broadcom/bcm4709-tplink-archer-c9-v1.dts#L106)
