---
name: jiorouter-family-install-path
type: device
description: JioRouter (filogic) boards share one install path — `jiorouter_initial_setup()` ubiformats `ubi`, creates a `u-boot-env` UBI volume and writes a `bootcmd` that drops `/signature` — which only works if the stock U-Boot reads its env from that UBI volume; that premise was established for the MT7986 AX6000s, and the recipe's `UBINIZE_OPTS`/`UBOOTENV_IN_UBI` do nothing
learned: openwrt/openwrt#25350 (JIDU6700, MT7981B), 2026-09-30
verified: sed -n '/^jiorouter_initial_setup/,/^}/p' target/linux/mediatek/filogic/base-files/lib/upgrade/platform.sh; grep -n 'UBOOTENV_IN_UBI\|UBINIZE_OPTS' include/image-commands.mk
---

**How the install works** (see `jiorouter_initial_setup()` in
`target/linux/mediatek/filogic/base-files/lib/upgrade/platform.sh`):

1. The procedure is TFTP + `bootm` of the initramfs from the stock U-Boot shell.
   Getting a shell needs credentials from the `MFG` partition.
2. `platform_pre_upgrade` → `jiorouter_initial_setup()` runs only when
   `rootfs_type` is tmpfs. It `ubiformat`s the mtd named `ubi`, creates volume 0
   `u-boot-env` (0x80000), writes `/etc/fw_env.config` as
   `0x0 0x80000 0x1f000 5`, and `fw_setenv`s
   `bootcmd='ubi read 46000000 kernel;fdt addr $(fdtcontroladdr);fdt rm /signature;bootm 0x46000000'`.
3. The uboot-envtools arm in `files/mediatek_filogic` recreates the same
   geometry on the installed system.

**The whole path assumes the stock U-Boot reads its env from the UBI volume
`u-boot-env`.** The only commit that states this is fe3efbd7da (AX6000
JIDU6101, MT7986A): "Stock U-Boot expects its environment in a UBI volume named
u-boot-env". If a model's U-Boot reads the raw `u-boot-env` MTD partition
instead, the new `bootcmd` is never seen, the stock `bootcmd` rejects the
unsigned FIT, and the device needs UART recovery. For a new family member on a
different SoC (the MT7981B JIDU6700), ask for a cold-boot serial log of the
*installed* system that shows `ubi read 46000000 kernel`.

**MAC sources differ per model, even within one DTS.**
- JIDU6101: `u-boot-env` `mac` (ASCII).
- JIDU6J01 family (`02_network` greps a model string from the first KiB of MFG):
  JIDU6J01/6201 binary at 0x0, JIDU6401 binary at 0x20, JIDU6601 text at 0x1d0,
  JIDU6701 ASCII `mac=`.

JIDU6701 is `DEVICE_ALT3` of the MT7986 `jiorouter_ax6000-jidu6j01` recipe, so
don't confuse it with the MT7981B JIDU6700 (#25350).

**The AX6000 SPI-NAND is Winbond W25N0xKV** (per 817b17cc34 and d42c59d039),
which is affected by the H-DIS/QE bug. The fixes are
817b17cc34 (pull-up on CS/HOLD/WP and pull-down on CLK/MOSI/MISO in the DTS) and
d42c59d039 (generic 6.18 backport of upstream 1c1a342aceec). A new JioRouter DTS
should carry the pull-ups.

**Recipe:** `UBINIZE_OPTS := -E 5` and `UBOOTENV_IN_UBI := 1` are copied
across the family but are read only by `Build/append-ubi` and
`Build/ubinize-image` (`include/image-commands.mk`). JioRouter recipes build only
`sysupgrade-tar`, so both lines are inert. That is harmless and a nit at most.

See also [[ci-builds-one-subtarget-per-target]] and [[uboot-envtools-no-pkg-release-bump]].

**Environment updates are initial-install only.** Verified again for #26314
(2026-11-01): the `rootfs_type=tmpfs` guard precedes every `fw_setenv` in
`jiorouter_initial_setup()`. A mocked execution of the extracted function
writes the environment for tmpfs and makes no writes for squashfs. Normal
`nand_do_upgrade` replaces kernel/rootfs volumes (see `nand.sh`
`nand_upgrade_prepare_ubi`) and preserves `u-boot-env`; changing defaults in
this helper does not migrate an installed system's persistent environment.
The installed environment configuration is now located at
`package/boot/uboot-tools/uboot-envtools/files/mediatek_filogic`.

**Origin of bootdelay=0, checked against PR #22201 discussion (2026-11-01):**
Hauke preferred `bootdelay=1` to preserve interruption on April 12
(https://github.com/openwrt/openwrt/pull/22201#discussion_r3070335376).
The author explained on April 16 that zero skips the autoboot countdown
after `mtkboardboot` fails, distinct from bootmenu delay
(https://github.com/openwrt/openwrt/pull/22201#discussion_r3094880776).
On May 14 Hauke accepted initializing the newly created environment and
included the earlier `bootdelay=0` block in the example
(https://github.com/openwrt/openwrt/pull/22201#discussion_r3241386792);
the author restored it. The later comment does not explicitly discuss
why zero was retained despite the earlier preference for one. Both
threads are resolved and not outdated.
