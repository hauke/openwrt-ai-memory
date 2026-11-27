---
name: gettext-host-selinux-probe
type: subsystem
description: gettext-tools uses gnulib's setfilecon probe to select optional libselinux for filesystem ACL support
learned: openwrt/openwrt#26843, 2026-11-21
---

gettext-tools 0.24.2 uses gnulib's `gl_LIBSELINUX` to probe `setfilecon`. On Linux, gnulib's ACL checks can add the result to `FILE_HAS_ACL_LIB`, which feeds libgettextlib. The pinned OpenWrt gnulib revision b22f5a303771 has the same SELinux opt-out logic as the cached gettext release.

An isolated configure comparison with real libselinux 3.10 headers and a shared library visible through `CPPFLAGS=-I…` and `LDFLAGS=-L…` produced `LIB_SELINUX = -lselinux` and `USE_SELINUX_SELINUX_H = 1` by default. Adding `--without-selinux` made the first substitution empty and the second 0. The generated `gettext-tools/gnulib-lib/Makefile` dropped `-lselinux` from `FILE_HAS_ACL_LIB` and selected the host's available `-lacl` fallback.
