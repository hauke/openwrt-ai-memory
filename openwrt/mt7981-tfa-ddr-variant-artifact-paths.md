---
name: mt7981-tfa-ddr-variant-artifact-paths
type: subsystem
description: MT7981 DDR speed selection couples TF-A dependency, U-Boot BL2_DDRTYPE and the image preloader argument; FIP consumes variant-specific BL31
learned: openwrt/openwrt#25812, 2026-10-29
verified: sed -n '247,255p;754,765p;789,795p' package/boot/arm-trusted-firmware-mediatek/Makefile; sed -n '1398,1407p' package/boot/uboot-mediatek/Makefile; sed -n '20,26p' target/linux/mediatek/image/filogic.mk
---

On openwrt-25.12, TF-A's `mt7981-spim-nand-ddr3-1866` variant sets
`DDR3_FREQ_1866:=1`, which is forwarded in `TFA_MAKE_FLAGS`. Its install
stages both `$(BUILD_VARIANT)-bl2.img` and `$(BUILD_VARIANT)-bl31.bin`.
The image `mt7981-bl2` helper reads the former using its argument;
U-Boot's `Build/fip-image` reads the latter using `BL2_SOC`,
`BL2_BOOTDEV` and `BL2_DDRTYPE`. Thus the DDR suffix also affects the
BL31 input filename, even though DDR initialization itself runs in BL2.
The matching TF-A package dependency supplies both staged files.
