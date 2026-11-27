---
name: nand-find-vs-attach-ubi
type: subsystem
description: nand_find_ubi maps an MTD name to its attached UBI device, whereas nand_attach_ubi can format after an attach failure
learned: openwrt/openwrt#22877, 2026-11-21
verified: rg -n 'nand_find_ubi\(|nand_find_volume\(|nand_attach_ubi\(|ubiformat' package/base-files/files/lib/upgrade/nand.sh
---

In `package/base-files/files/lib/upgrade/nand.sh`, `nand_find_ubi` matches the named MTD's index against `/sys/class/ubi/ubi*/mtd_num`. `nand_find_volume` matches the volume's sysfs `name` under that UBI device. The MTD name `ubi0` does not imply a Linux UBI device number. `nand_attach_ubi` is an upgrade helper with a format-and-retry fallback if the attach produces no matching UBI device, so it is unsuitable for probing a partition whose existing data must be preserved.
