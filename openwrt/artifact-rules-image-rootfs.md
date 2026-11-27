---
name: artifact-rules-image-rootfs
type: subsystem
description: two include/image.mk traps that decide whether a review finding is real — $(IMAGE_ROOTFS) is a phony name inside ARTIFACT/ recipes, and IMAGE_SIZE on its own is not a build-time check
learned: openwrt/openwrt#22485, 2026-08-16 and 2026-08-18
verified: sed -n '760p;781p;842p' include/image.mk; sed -n '3,4p;315p' include/image-commands.mk; tail -5 scripts/sysupgrade-tar.sh
---

`IMAGE_KERNEL` and `IMAGE_ROOTFS` are plain positional references, defined once in
`include/image-commands.mk:3-4` as `$(word 1,$^)` and `$(word 2,$^)`. Their meaning
therefore depends on **which rule** the Build step runs under:

* `Device/Build/image` (`include/image.mk:781`) — prerequisites are
  `KDIR_KERNEL_IMAGE ROOTFS/… [<dev>-initramfs-images]`, so word 1 = kernel and
  word 2 = rootfs. Both correct.
* `Device/Build/artifact` (`include/image.mk:842`) — prerequisites are
  `KDIR_KERNEL_IMAGE [<dev>-initramfs-images] <dev>-images`. Word 1 is still the
  per-device kernel (`$(KDIR)/<device>-kernel.bin`, `KERNEL_SUFFIX := -kernel.bin`),
  but **word 2 is the phony target name** `<device>-initramfs-images` — a string, not
  a file.

So any `ARTIFACT/x := … | sysupgrade-tar | …` is wrong twice over: the tar gets the
*regular* kernel rather than whatever the pipeline built, and `--rootfs` points at a
non-existent path. `scripts/sysupgrade-tar.sh` neither checks that `cp "$rootfs" …/root`
succeeded nor propagates its status (`err` comes from the `tar` subshell afterwards), so
the build **succeeds** and emits a metadata-signed tarball holding only `CONTROL` and
`kernel`. Flashing it wipes the rootfs volume.

Related trap in the same family: `sysupgrade-tar` **overwrites** `$@`
(`cp "$tmpdir/sysupgrade.tar" "$outfile"`), so anything piped into it — e.g. a preceding
`append-image-stage initramfs-kernel.bin` — is discarded. `ubinize-kernel` by contrast
does consume `$@`, which is why `ARTIFACT/initramfs-factory.ubi := append-image-stage … |
ubinize-kernel` is a correct idiom and appears on ~8 filogic devices.

Two facts that decide the severity of such a finding:

* `grep -rn "ARTIFACT/.*sysupgrade-tar" target/linux/` — zero legitimate users in-tree,
  so it is never "existing precedent". The working way to force a kernel is
  `sysupgrade-tar kernel=$$$$@` inside an `IMAGE/` (`tenda_be12-pro`).
* Artifacts guarded by `ifneq ($(CONFIG_TARGET_ROOTFS_INITRAMFS),)` **do** reach the
  download server even though filogic's FEATURES say `separate_ramdisk` (not `ramdisk`,
  so the symbol defaults to n locally): the official snapshots carry
  `…-initramfs-factory.ubi` / `…-initramfs-kernel.bin`. Check with
  `curl -s https://downloads.openwrt.org/snapshots/targets/<t>/<st>/ | grep initramfs`
  before calling such a defect harmless.

## `IMAGE_SIZE` alone checks nothing

Adding `IMAGE_SIZE := …` to a device recipe does **not** create a build-time size
guard, so "there is no `IMAGE_SIZE`, an oversized rootfs won't be caught" is only
half an answer — asking for the variable without `check-size` fixes nothing.

* `Build/check-size` (`include/image-commands.mk:315`) defaults its limit to
  `$(IMAGE_SIZE)` but has to be **invoked explicitly** from the `IMAGE/…` recipe.
* `include/image.mk` auto-applies it in exactly one place — `:760`, for
  `KERNEL_SIZE`. There is no equivalent for `IMAGE_SIZE`.
* Otherwise `IMAGE_SIZE` only reaches `json_add_image_info.py` (`image.mk:696`),
  i.e. the firmware-selector / ASU metadata. `Build/append-metadata` does not
  carry it. (`UBI_NAND_SIZE_LIMIT`, `image-commands.mk:194`, uses it too, but only
  when `NAND_SIZE` is also set.)

Setting it without `check-size` is still normal practice rather than a defect:
68 of the 106 filogic devices using
`IMAGE/sysupgrade.bin := sysupgrade-tar | append-metadata` do exactly that,
`glinet_gl-mt3600be` included. Recommend `| check-size` only when a real guard is
wanted, and note that for a UBI board the honest limit is the *usable* space, not
the raw partition: at 256 KiB PEB / 4096 B page the LEB is 248 KiB, so a
`0x1d700000` partition (1884 PEBs) holds ~458 MiB, roughly 24 MiB under its raw
size.

See also [[mt7987-target-conventions]] and [[ev-sw-gpio-keys-dead]].
