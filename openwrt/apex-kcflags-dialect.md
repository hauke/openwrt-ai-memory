---
name: apex-kcflags-dialect
type: subsystem
description: APEX 1.6.10-openwrt feeds KCFLAGS into target C commands via KBUILD_CFLAGS, and its bundled Linux headers require a pre-C23 dialect
learned: openwrt/openwrt#26842, 2026-11-21
---

APEX 1.6.10-openwrt appends command-line `KCFLAGS` to `KBUILD_CFLAGS` in its top-level Makefile. `scripts/Makefile.lib` passes this through `_c_flags` to the C compile rule in `scripts/Makefile.build`. OpenWrt's `TARGET_CONFIGURE_OPTS` supplies the compiler but does not pass `TARGET_CFLAGS` to that rule.

In the cached source, create the usual `include/asm -> asm-arm` link and syntax-check a translation unit that includes `linux/stddef.h` and `linux/types.h` with `gcc -D__KERNEL__ -nostdinc -Iinclude -x c -fsyntax-only`. With host GCC 16.2.1, `-std=gnu23` rejects the `false` enumerator and `bool` typedef, while `-std=gnu17` passes. Configuring each IXP4xx profile and using `make -k -n ARCH=arm CC='clang --target=armeb-linux-gnueabi' LD=ld.lld KBUILD_HAVE_NLS=no KCFLAGS=-std=gnu17 V=1 clean all` exposes the target C compile lines without an ARM GCC toolchain. The linker diagnostics in this dry run are incidental to the flag check.
