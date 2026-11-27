---
name: glibc-libm-symbol-version-and-packaging
type: subsystem
description: glibc 2.44 adds a GLIBC_2.44 node to AArch64 libm for cosh and sinh, and OpenWrt copies libm.so.6 into libc from TOOLCHAIN_DIR
learned: openwrt/openwrt#24613, 2026-11-21
---

glibc `21442dba0d0b` adds `cosh` and `sinh` under `GLIBC_2.44` in `sysdeps/unix/sysv/linux/aarch64/libm.abilist`. The old pin `4070d808bea1` lacked that node. The OpenWrt `Package/glibc/install` recipe in `package/libs/toolchain/Makefile` copies `$(TOOLCHAIN_DIR)/lib/libm.so.*` into the image's `/lib`. The toolchain directory name contains the GCC version and libc family but no glibc version, as defined in `rules.mk`. Compare the version definitions in the actual image's `/lib/libm.so.6` with `readelf --version-info` on the linked consumer. The SONAME is `libm.so.6` across the change.

A native GCC 16 build of the patched 2.44 sources configured with `--prefix=/usr --enable-kernel=6.6.0 --disable-werror` exported both default-version symbols. A probe linked with `-fno-builtin` and the resulting `libm.so.6` ran under the resulting loader via `elf/ld.so --library-path <dir> <probe>`, where the directory contained symlinks to `math/libm.so` and `libc.so` with their SONAMEs.
