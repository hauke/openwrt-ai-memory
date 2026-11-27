---
name: mbedtls-i386-aes-object-check
type: tooling
description: mbedTLS aes.c can be compiled with host GCC in OpenWrt x86/generic's Pentium 4 mode using only musl headers from the cache
learned: openwrt/openwrt#26821, 2026-11-21
---

For an mbedTLS AES compile check without an i386 cross-toolchain or host
32-bit glibc headers, extract musl 1.2.6 into a fresh scratch tree and run
`make -C <musl-tree> ARCH=i386 prefix=<scratch-sysroot> install-headers`.
From the patched mbedTLS 3.6.8 tree, compile with
`gcc -m32 -march=pentium4 -nostdinc -isystem "$(gcc -print-file-name=include)" -isystem <scratch-sysroot>/include -Iinclude -Ilibrary -O2 -Wall -Wextra -Werror -Warray-bounds -fPIC -c library/aes.c`.
This worked with GCC 16.2.1. For the x86-64 control use a fresh musl source
tree and a separate prefix with `ARCH=x86_64`; reusing the i386 build tree
reuses generated i386 headers.

In 3.6.8, i386 defines `MBEDTLS_ARCH_IS_X86`, while x86-64 defines
`MBEDTLS_ARCH_IS_X64`. The host GCC 16.2.1 compile passed on both sides of
the GCC 15.3 workaround, so this smoke check alone cannot verify the original
GCC 15.3 warning.
