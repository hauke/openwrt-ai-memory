---
name: at91bootstrap-shared-v3-v4-patches
type: subsystem
description: AT91Bootstrap patches are shared by the v3 and v4 source pins, and its bin target and image staging use unversioned binary paths
learned: openwrt/openwrt#26819, 2026-11-21
verified: git show upstream/main:package/boot/at91bootstrap/Makefile
---

The AT91Bootstrap recipe selects v3.10.4 for non-SAM9X60 sam9x configurations and when the SAMA5D4 secure SPI package is configured. It selects v4.0.10 otherwise. Both source pins use the package's default patch directory through include/quilt.mk. The v4 source is in the download cache and GitHub codeload served the v3 pin. The C23 types.h guard applied to both with patch -F0, with a 22-line offset on v3 because of its longer license header. Arm GNU 15.2.Rel1 standalone builds of sama7g5eksd_uboot_defconfig (v4) and at91sam9x5eksd_uboot_defconfig (v3) reproduced the bool typedef error before the patch and produced binaries after it. Arm GNU 12.3.Rel1 also built both patched profiles.

at91bootstrap.mk selects PKG_TARGETS := bin. include/package-bin.mk copies files to BIN_DIR under the package name, and Build/InstallDev places the variant-named binary in STAGING_DIR_IMAGE. Neither binary path incorporates PKG_RELEASE.
