---
name: fstools-overlay-selection
type: subsystem
description: fstools picks the rootfs_data volume by driver priority (ubi 20 beats rootdisk 0) and its filesystem by free space alone (>100 MiB wants mkfs.f2fs, with no check that it exists)
learned: openwrt/openwrt#24755, 2026-08-29
verified: grep -rn 'priority' /home/hauke/openwrt/openwrt-harness/harness/repos/fstools/libfstools/*.c; grep -n -A8 'static bool use_f2fs' /home/hauke/openwrt/openwrt-harness/harness/repos/fstools/libfstools/common.c
---

Two facts from `fstools` that decide whether a block-rootfs device's overlay
works, both checkable in the sibling checkout without a build.

**Which volume wins.** `volume_find("rootfs_data")` walks the drivers in
descending `priority` (`libfstools/volume.c`): `fit` 30, `partname` 25, `ubi`
20, `mtd` 10, and `rootdisk` with no `.priority` field at all, i.e. 0. So on a
board that boots from a card *and* has a UBI attached, the UBI's `rootfs_data`
volume is used and the card's post-squashfs overlay is not. Keeping the two
media apart therefore depends on the UBI never attaching.

**Which filesystem it gets.** `block_volume_format()` calls `use_f2fs(v, offset,
bdev)`, which after the `fstools_overlay_fstype=` cmdline override decides on
size alone:

    if (ioctl(fd, BLKGETSIZE64, &size) == 0)
            ret = size - offset > F2FS_MINSIZE;   /* 100 MiB, common.h */

then runs `mkfs.f2fs` or `mkfs.ext4` through `system()`. Nothing checks that the
binary is on the image. For the `rootdisk` driver `bdev` is the whole root
partition and `offset` is the squashfs size rounded up to 64 KiB, so the
threshold moves with `CONFIG_TARGET_ROOTFS_PARTSIZE`: a device that ships only
`e2fsprogs` formats fine at the 104 MiB default and silently stops formatting
once the partition grows. That is why every target producing a block-rootfs
image pairs `CONFIG_F2FS_FS=y` with `mkf2fs` — 13 target configs and 18
target/subtarget Makefiles on main; `apm821xx/sata`, the only other subtarget
that adds `boot-part rootfs-part` from its own `target.mk`, does both.

`rootdisk` also needs `CONFIG_BLK_DEV_LOOP`: it attaches a loop device at the
post-squashfs offset before formatting.

See also [[ubi-auto-attach-failure-is-safe]].
