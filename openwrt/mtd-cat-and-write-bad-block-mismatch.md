---
name: mtd-cat-and-write-bad-block-mismatch
type: subsystem
description: A partition-sized cat dump follows physical MTD offsets, while OpenWrt mtd write skips bad NAND eraseblocks without consuming input
learned: openwrt/openwrt#22877, 2026-11-21
---

A partition-sized `cat /dev/mtdN` dump and a default OpenWrt `mtd write` use different address mappings on NAND with bad blocks. Linux 6.18.55's `mtdchar_read()` reads at the current physical offset and advances by the bytes read, including returned data on ECC errors. OpenWrt's `mtd_write()` checks the destination block with `mtd_block_is_bad()` and advances the destination descriptor past a bad eraseblock without dropping input bytes. A physical dump therefore can be shifted past the first bad block and can exceed the writable capacity. A recovery procedure needs paired backup and restore semantics appropriate to its partition format and bootloader.

Verified in Linux v6.18.55 `drivers/mtd/mtdchar.c` and OpenWrt `package/system/mtd/src/mtd.c` at 8e1c89a807.
