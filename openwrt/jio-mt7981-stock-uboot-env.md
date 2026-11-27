---
name: jio-mt7981-stock-uboot-env
type: device
description: Stock U-Boot on the MT7981B JIDU6700 and JE6000 reads the 512 KiB u-boot-env UBI volume in ubi
learned: openwrt/openwrt#25563, 2026-11-22
---

Stock U-Boot serial captures for both 256 MiB MT7981B Jio models identify
the JIDU6801Jiowave boot firmware and explicitly show it reading 524288
bytes from the `u-boot-env` UBI volume. The JE6000 capture is in the
[PR #25563 bootloader log](https://github.com/openwrt/openwrt/pull/25563).
The [JIDU6700 cold-boot capture](https://github.com/openwrt/openwrt/pull/25350#issuecomment-5948337094)
also shows the bootloader reading the `kernel` UBI volume after the OEM
slots are marked invalid, then Linux identifying the board as JIDU6700.

Both Linux logs in #25563 show `ubi` at 0x580000–0x9180000 with 128 KiB
PEBs and 124 KiB LEBs. The initial setup and installed env scripts agree
on the 0x80000-byte environment and 0x1f000 LEB geometry. The fixed MTD
map has a separate read-only partition named `u-boot-env` as well.

This is the MT7981B evidence for the install mechanism recorded in
[[jiorouter-family-install-path]], which was originally verified on
MT7986 AX6000.
