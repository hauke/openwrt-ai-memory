---
name: nand-upgrade-tar-write-status
type: subsystem
description: nand_upgrade_tar can return success after failed UBI volume writes, including when called twice by MediaTek's dual-slot helper
learned: openwrt/openwrt#26729, 2026-11-22
---

At OpenWrt d26a70692b, `nand_upgrade_tar()` checks volume preparation, then runs the rootfs and kernel write pipelines and returns 0 without testing their results. `mtk_dual_boot_flash_both_slots()` uses `nand_do_flash_file` twice and tests its return status. On a tar image, that status comes from `nand_upgrade_tar()`.

A host check can source `nand.sh` (omit its absolute `/lib/functions.sh` include), `common.sh` and Filogic `platform.sh`. Pass a fixture tar with kernel and squashfs members. Stub the MTD and UBI discovery/manipulation commands, make `ubiupdatevol` drain stdin and fail only for the rootfs volumes, and stub environment writes and reboot. Both kernel writes, both environment writes, and the success log still run. The test exercises the scripts' control flow with no flash device.

Verified in `package/base-files/files/lib/upgrade/nand.sh` and `target/linux/mediatek/filogic/base-files/lib/upgrade/platform.sh`, and with the host check above.
