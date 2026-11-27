---
name: tplink-safeloader-firmware-split
type: subsystem
description: SafeLoader splits a firmware entry into kernel and root filesystem using absolute flash offsets
learned: "openwrt/firmware-utils#95, 2026-11-22"
verified: "git show upstream/master:src/tplink-safeloader.c | rg -n 'Align partition start|file_system_partition->base =|file_system_partition->size ='"
---

SafeLoader replaces a board’s combined `firmware` entry with `os-image`
and `file-system` at image generation time. The latter starts at the absolute
firmware base plus the kernel length, rounded up to 64 KiB for factory
images. Its available length is the distance from that start to the
absolute end of `firmware` (`firmware.base + firmware.size`).
`tplink-safeloader -i` labels the container’s payload offsets as
`Firmware image partitions` and the embedded flash offsets as
`[Partition table]`.
