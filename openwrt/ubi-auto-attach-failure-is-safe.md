---
name: ubi-auto-attach-failure-is-safe
type: false-positive
description: OpenWrt's auto-attach of an MTD partition named "ubi"/"data" fails harmlessly on a VID-header-offset mismatch — every PEB lands on ai->erase, but ubi_read_volume_table() bails first and ubi_wl_init() never runs
learned: openwrt/openwrt#24755, 2026-08-29
verified: sed -n '1615,1630p' drivers/mtd/ubi/attach.c   # in an extracted kernel tree: read_volume_table before wl_init
---

`target/linux/generic/pending-6.18/490-ubi-auto-attach-mtd-device-named-ubi-or-data-on-boot.patch`
makes `ubi_init_attach()` call `ubi_auto_attach()` on **every** boot where UBI is
built in, `CONFIG_MTD_ROOTFS_ROOT_DEV=y` and no `ubi.mtd=` was passed. It looks
up the partition names `ubi` and `data` only, and attaches with
`vid_hdr_offset = 0`, i.e. whatever `io_init()` computes (`ALIGN(64,
hdrs_min_io_size)` — 512 for a 2 KiB-page NAND with soft BCH at 512 B subpages).

So renaming a NAND partition to `ubi` opts it into that path, and a UBI written
with a different offset (e.g. `-O 2048`, which the factory bootloader may
require) fails to attach on every such boot. The obvious suspicion — that UBI
then erases the flash — is wrong, and the margin is thin enough to be worth
recording:

- `validate_ec_hdr()` rejects each PEB with `bad VID header offset N, expected M`
  → `UBI_IO_BAD_HDR`, so `scan_peb()` sets `ec_err` and reads the VID header at
  the *computed* offset, which is erased → `UBI_IO_FF`;
- with `ec_err` set, that branch does `add_to_list(..., &ai->erase)`, so every
  PEB ends up on the erase list;
- but `ai->empty_peb_count` stayed 0, so `ai->is_empty` is 0, so
  `ubi_read_volume_table()` returns `-EINVAL` ("the layout volume was not
  found") — and `ubi_attach()` calls it *before* `ubi_wl_init()`, which is what
  would have acted on `ai->erase`.

On a fully erased NAND the `UBI#` magic check in `ubi_auto_attach()` fails
first, so that case never attaches either. Net effect is log noise, nothing
more.

See also [[fstools-overlay-selection]] for why a *successful* attach would have
mattered.
