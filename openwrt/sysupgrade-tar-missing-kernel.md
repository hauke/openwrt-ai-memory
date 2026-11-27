---
name: sysupgrade-tar-missing-kernel
type: tooling
description: sysupgrade-tar.sh can exit zero with a missing explicitly supplied kernel when the rootfs is readable
learned: openwrt/openwrt#26729, 2026-11-22
---

At OpenWrt d26a70692b, `scripts/sysupgrade-tar.sh` accepts a readable rootfs when the kernel path is missing. It reports the failed kernel copy, then exits with the tar command's success and produces a tar with `CONTROL` and `root` but no `kernel`. A factory wrapper that consumes the tar can therefore still emit a file.

Verified with a SquashFS from the build host's `mksquashfs4` and `TOPDIR="$PWD" sh scripts/sysupgrade-tar.sh --board fixture --kernel <missing-path> --rootfs <readable-squashfs> <output>`, followed by `tar tf <output>`. For recipes that source `$(BIN_DIR)/$(KERNEL_INITRAMFS_IMAGE)`, `include/image.mk` defines that initramfs build only outside ImageBuilder and only when `CONFIG_TARGET_ROOTFS_INITRAMFS` is enabled. `target/imagebuilder/Makefile` omits the initramfs build inputs from the bundle.
