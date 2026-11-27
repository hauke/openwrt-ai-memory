---
name: tplink-safeloader-rootfs-capacity
type: subsystem
description: Dynamic SafeLoader layouts check padded rootfs payload size in both factory and sysupgrade modes
learned: openwrt/firmware-utils#94, 2026-11-22
verified: >-
  git show upstream/master:src/tplink-safeloader.c | rg -n 'len = ALIGN\(len \+ file_system_partition->base|file_system_partition->base =|image_parts\[j\]\.size > info->partitions\[i\]\.size|\*len = flash_last_partition->base|parts\[i\]\.size > flash_parts\[j\]\.size'
---

With `-j`, both factory and sysupgrade generation round up the absolute
rootfs end to a 64 KiB boundary and add a four-byte JFFS2 EOF marker. Both generators compare the padded payload length against the flash
partition's size. The factory format serializes that capacity in the
embedded flash table, while sysupgrade length and bytes come from the
partition offsets and actual payload sizes.

For the Archer C7 v5 with a 2,085,904-byte kernel, CMake-built binaries
confirmed that a factory rootfs with a flash capacity of `0xd00000`
accepts exactly that much raw data without `-j`. With `-j`, the maximum
raw payload is `0xcf0000` because the EOF marker needs room after alignment.

See also [[tplink-safeloader-firmware-split]].
