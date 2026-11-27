---
name: bzip2-24-10-flag-paths
type: subsystem
description: 24.10 fortify defines already travel through TARGET_CFLAGS; bzip2 ignores CPPFLAGS in both upstream makefiles
learned: openwrt/openwrt#23719, 2026-10-27
verified: rg -n 'FORTIFY|CPPFLAGS' include/hardening.mk; inspect Makefile and Makefile-libbz2_so from cached bzip2-1.0.8.tar.gz
---

On openwrt-24.10, include/hardening.mk adds `_FORTIFY_SOURCE` to TARGET_CFLAGS, not TARGET_CPPFLAGS. Consequently bzip2's forwarding of CPPFLAGS into CFLAGS does not newly enable fortify on this branch. Both bzip2 1.0.8 makefiles use CFLAGS in explicit compile recipes and omit CPPFLAGS; forwarding CPPFLAGS via CFLAGS is effective for other preprocessor flags. Both ordinary and shared builds passed host smoke tests with the backported changes.
