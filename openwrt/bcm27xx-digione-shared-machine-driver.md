---
name: bcm27xx-digione-shared-machine-driver
type: subsystem
description: BCM27xx DigiOne uses the shared rpi-wm8804-soundcard machine module
learned: openwrt/openwrt#26288, 2026-10-31
verified: rg -n 'SND_BCM2708_SOC_ALLO_DIGIONE|SND_RPI_WM8804_SOUNDCARD|snd-soc-rpi-wm8804-soundcard' target/linux/bcm27xx/patches-6.18/0069* target/linux/bcm27xx/modules/sound.mk
---

BCM27xx's 6.18 patch 0069 defines `SND_BCM2708_SOC_ALLO_DIGIONE` as selecting `SND_RPI_WM8804_SOUNDCARD`; it does not build a separate DigiOne machine module. The shared driver matches `allo,allo-digione`. `kmod-sound-soc-rpi-wm8804-soundcard` packages and autoloads `snd-soc-rpi-wm8804-soundcard.ko`, and the DigiOne package depends on it. Removing a separate DigiOne autoload entry therefore preserves machine-driver loading.
