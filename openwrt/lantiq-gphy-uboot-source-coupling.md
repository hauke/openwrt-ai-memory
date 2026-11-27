---
name: lantiq-gphy-uboot-source-coupling
type: subsystem
description: uboot-lantiq embeds four xRX200 firmware blobs directly from the firmware package source directory
learned: openwrt/openwrt#26308, 2026-11-01
verified: sed -n '354,368p' package/boot/uboot-lantiq/Makefile
---

`package/boot/uboot-lantiq/Makefile` sets `FIRMWARE_LANTIQ_SOURCE` to `package/firmware/lantiq/lantiq-gphy-firmware/files/`. Its `Build/Prepare` calls `CompressVR9Firmware` for PHY11G and PHY22F, each A14 and A22. These four source files become compressed blobs under `arch/mips/cpu/mips32/vrx200/` in the U-Boot build directory. Moving firmware into a download-only package changes a bootloader input path too; replacing the files at their existing paths also changes the embedded bootloader firmware.
