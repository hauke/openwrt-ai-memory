---
name: uboot-mediatek-bot-warnings-and-snand-clock
type: false-positive
description: The bot's two warnings on a per-board `uboot-mediatek` patch edit are usually noise (97/143 patches have no git header; per-board DTS fixes rarely bump PKG_RELEASE), and 52 MHz SPI-NAND is the MT7986 majority form in both kernel DTS and U-Boot patches
learned: openwrt/openwrt#25246, 2026-09-26
verified: cd package/boot/uboot-mediatek/patches && for f in *.patch; do head -1 $f | grep -q '^From ' || echo $f; done | wc -l
---

**Missing git header.** On main (2026-09-26) 97 of the 143 patches in
`package/boot/uboot-mediatek/patches/` begin with a bare `--- /dev/null` diff
instead of a `From <sha>` header. Board-support patches (`4xx-add-<board>.patch`)
are written this way. A one-line edit to one of them does not need a header added.

**PKG_RELEASE.** `uboot-mediatek` had no `PKG_RELEASE` until beed758233 added
`PKG_RELEASE:=1` (2026-09). Most per-board DTS/defconfig fixes to its patches do
not bump it: 74824d68c6, 4aaabd3a4b, baa020f6bf and eeaafc5ae2 all left it alone.
The resulting FIP/BL2 artifacts are flashed by hand, not through sysupgrade, so the
bump is optional. Leave the call to the maintainer and do not report it as blocking.
Check: `git log -G'PKG_RELEASE' -- package/boot/uboot-mediatek/Makefile`.

**MT7986 SPI-NAND clock.** Across `target/linux/mediatek/dts/` MT7986 `spi-nand`
nodes, 16 use `<52000000>` and 8 use `<20000000>`. The upstream `mt7986a-rfb.dts`
uses 10 MHz, so it is not a useful precedent. In U-Boot patches, 12 of 14 mt7986
`spi_nand` nodes are at 52 MHz. `spi_nand@1 { reg = <1>; }` in U-Boot patches is an
established form (5 files), not a chip-select bug. On 6.18, the GigaDevice
`read_cache_variants_1gq5` ops set no per-op max frequency, so the DT value is what
limits the clock. A 20→52 MHz raise is settled by that precedent plus
`drive-strength = <MTK_DRIVE_8mA>` on the `spi0` pins. What is left to ask for is a
real-hardware test of the U-Boot side.
