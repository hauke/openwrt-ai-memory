---
name: uboot-zero-delay-menu-runs-entry-zero
type: subsystem
description: U-Boot AUTOBOOT_MENU_SHOW with a zero environment bootdelay immediately runs bootmenu_0, so an entry with saveenv writes persistent storage even from a RAM-loaded U-Boot.
learned: openwrt/openwrt#26816, 2026-11-22
verified: sed -n '459,474p' common/autoboot.c; sed -n '546,563p' cmd/bootmenu.c
---

In the patched U-Boot 2026.07 source used by OpenWrt's
`uboot-mediatek`, `bootdelay_process()` reads `bootdelay` from the active
environment, falling back to the Kconfig value. It passes that delay to
`menu_show()` when `CONFIG_AUTOBOOT_MENU_SHOW=y`. At zero delay,
`bootmenu_show()` executes the command attached to `bootmenu_0` immediately.
Loading U-Boot into RAM leaves its configured environment backend active.
On MT7981 eMMC builds, `env/mmc.c` takes the environment write addresses from
the MMC backend, which uses the compiled offsets when DT and software
partition lookup are disabled. A default entry that calls `saveenv` can
therefore modify the existing eMMC environment before a UART recovery
initramfs is available.
