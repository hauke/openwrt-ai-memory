---
name: tplink-safeloader-soft-version-sysupgrade
type: subsystem
description: CPE710 v2 includes soft-version in its raw sysupgrade image
learned: openwrt/firmware-utils#79, 2026-11-22
verified: git show upstream/master:src/tplink-safeloader.c | rg -n 'CPE710V2|make_soft_version|info->soft_ver_compat_level == 0|sizeof\(s\), info->part_trail|if \(data_len >= offsetof\(struct soft_version, compat_level\)\)'
---

CPE710 v2 sysupgrade includes `soft-version` because the board's range runs from `os-image` through `support-list`. In a generated `tplink-safeloader -B CPE710V2 -S` image, the `soft-version` header starts at image offset `0xf40000`, corresponding to flash offset `0xfb0000`. The supported OpenWrt CPE710 v2 recipe builds `-S` images and its MTD firmware partition spans that address. The EAP615-Wall profile ends at `file-system` before the metadata region, so its sysupgrade image excludes `soft-version`.

At firmware-utils commit `dcf2ab2`, numeric versions serialize 12 payload bytes at compatibility level zero and 16 at a nonzero level. The latter path uses `sizeof(s)`. Factory images serialize the payload with an 8-byte header and an optional one-byte trailer. Raw sysupgrade copies selected partitions at their flash-relative offsets, so file length can stay constant across a metadata change.
