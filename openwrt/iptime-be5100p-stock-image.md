---
name: iptime-be5100p-stock-image
type: device
description: ipTIME BE5100plus stock 16.00.8 carries a readable FIT DTB and documents a four-sector raw environment window
learned: openwrt/openwrt#26729, 2026-11-22
---

The [stock 16.00.8 download](https://iptime.com/support/downloads/27833?dftid=1025) (`be5100p_ml_16_008.bin`, SHA-256 `b36de2badb94fc9f11ec49d438fdbe8e6995bfe749c07fca30709905791f0b42`) has model `be5100p`, version text at `0x24`, and a tar payload at `0x38`. The little-endian word at `0x30` is the payload length. The word at `0x34` is the bitwise complement of Python's `zlib.crc32` over the whole file with that word zeroed.

`tail -c +57` exposes `sysupgrade-image-mt7987a-spim-nand-be5100p/{kernel,root,CONTROL}`. Extract FIT image index 1 with `dumpimage -T flat_dt -p 1` to read the stock DTB. It declares `efm,be5100p`, NAND partitions BL2 at `0x0+0x100000`, u-boot-env at `0x100000+0x80000`, Factory at `0x180000+0x400000`, FIP at `0x580000+0x200000`, and ubi at `0x780000+0x7080000`. The stock 2.5 GbE WAN runs on internal PHY address 15 and the radio reset GPIO is 38.

The stock SquashFS `etc/uci-defaults/30_uboot-envtools` configures the `u-boot-env` MTD with offset `0x0`, env size `0x4000`, erase size `0x20000`, and 4 sectors. Its `etc/init.d/reset_boot_count` writes 1 to `/proc/reset_boot_count` when the vendor `boot_param` module parameter enables it. Both were read with `unsquashfs -cat`.
