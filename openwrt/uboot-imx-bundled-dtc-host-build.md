---
name: uboot-imx-bundled-dtc-host-build
type: tooling
description: U-Boot 2026.04 scripts_dtc builds bundled dtc and pylibfdt independently of i.MX boot firmware and exposes both host dependency failures
learned: openwrt/openwrt#26856, 2026-11-21
---

On the OpenWrt-patched U-Boot 2026.04 source, configure `imx8mp_olimex_som_evb_defconfig` with the OpenWrt AArch64 toolchain and run `make O=<out> CROSS_COMPILE=aarch64-openwrt-linux-musl- scripts_dtc` without setting `DTC`. This builds the bundled dtc, fdtoverlay and pylibfdt without BL31 or DDR training firmware. Import libfdt with `PYTHONPATH=<out>/scripts/dtc/pylibfdt` and exercise it on a DTB made by the resulting dtc.

In the unmodified 2026.04 dtc Makefile, an empty `PKG_CONFIG_SYSROOT_DIR` makes the YAML header test look at `/usr/include/yaml.h`. With that file present, an isolated `PKG_CONFIG_LIBDIR` lacking `yaml-0.1.pc` reproduces unresolved YAML symbols at host link time. Pointing `PKG_CONFIG_SYSROOT_DIR` at a nonexistent directory disables YAML in that Makefile and isolates the SWIG 4.5.1 alias failure.
