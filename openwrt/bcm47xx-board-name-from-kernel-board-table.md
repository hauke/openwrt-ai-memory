---
name: bcm47xx-board-name-from-kernel-board-table
type: subsystem
description: Since 6d9b4a4c41 (main) / its 25.12 pick, bcm47xx `board_name` is the kernel's `bcm47xx_board_get_name()` string lowercased into `vendor,model-variant` (unknown boards → `unknown,board`); the old nvram `boardtype:boardnum` lives in /tmp/sysinfo/boardtype; bcm47xx images carry no fwtool metadata, so board_name never gates sysupgrade
learned: openwrt/openwrt#25443, 2026-10-04
verified: git --git-dir=$LINUX_GIT show v6.12.108:arch/mips/bcm47xx/setup.c | grep -n mips_set_machine_name; grep -rn append-metadata target/linux/bcm47xx/image/
---

`target/linux/bcm47xx/base-files/lib/preinit/01_sysinfo` takes the `machine` line
of `/proc/cpuinfo`. That line is `mips_set_machine_name(bcm47xx_board_get_name())` in
`arch/mips/bcm47xx/setup.c`. The script lowercases it, turns the first space into
`,` and the remaining spaces into `-`: `Netgear WNR3500L` → `netgear,wnr3500l`. So
whether a profile is ASU-matchable is decided by the name table in
`arch/mips/bcm47xx/board.c` (119 entries on 6.12.108, no OpenWrt patch edits the
names). A board the table lacks reports `Unknown Board` → `unknown,board`.
`Linksys WRT54G/GS/GL` yields a `/` in the value. That is harmless, because bcm47xx
never uses board_name as a path.

Quick audit: extract `{{BCM47XX_BOARD_*, "<name>"}` from board.c, apply the transform,
and compare with each recipe's `SUPPORTED_DEVICES` (default `$(subst _,$(comma),$(1))`).
At the 25.12 pick, 7 of the 23 published per-device mips74k profiles had no table
entry: `asus_rt-ac53u`, `-n14uhp`, `-n66w`, `linksys_e1550-v1`, `e2500-v1/-v2/-v2.1`.

The nvram value moved to `/tmp/sysinfo/boardtype`. Its only consumer is
`etc/board.d/01_network`. No bcm47xx recipe appends fwtool metadata and
`REQUIRE_IMAGE_METADATA` is unset, so `fwtool_check_image` returns 0 and a changed
board_name cannot fail a sysupgrade. The target's `platform.sh` checks by
`/tmp/sysinfo/model` and image magic. See also [[device-name-vs-board-name]] and
[[require-image-metadata-only-gates-metadata-less]].
