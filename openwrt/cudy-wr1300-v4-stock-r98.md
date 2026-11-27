---
name: cudy-wr1300-v4-stock-r98
type: device
description: Cudy WR1300 v4 stock 2.5.41 identifies as R98 in supported_devices despite version.board being ramips
learned: openwrt/openwrt#26322, 2026-11-21
verified: unzip -p WR1300V4-R98-2.5.41-20261014-101624-flash.zip '*.bin' | tail -c 300 | strings
---

Cudy's WR1300 v4 stock 2.5.41 flash image ends in fwtool metadata with `supported_devices: ["R98"]` and `version.board: "ramips"`. The archive is available on the [WR1300 v4 download page](https://www.cudy.com/en-eu/pages/download-center/wr1300-4-0). The outer flash image has no raw FDT magic. The DTB is inside the compressed kernel. The OpenWrt 23.05.5 conversion image is a separate artifact.

See also [[cudy-oem-firmware-dtb]].

The 2.5.41 flash image has a SquashFS at `0x3313bf`. Its
`lib/upgrade/fwtool.sh` checks exact matches in `supported_devices` only, and
`sbin/sysupgrade` exports `REQUIRE_IMAGE_METADATA=1`. In main's actual
`include/image-commands.mk` metadata output for a compat 1.1 profile, exact
aliases go in `new_supported_devices`. The legacy array has one diagnostic
string, so a legacy exact-match checker rejects the image even if the alias
appears inside that diagnostic.

The first `0x30000` bytes of this stock image contain the U-Boot strings
`recovery.bin` and `serverip=192.168.1.88`.

The 2.4.22 and 2.5.41 stock flash dumps have a legacy uImage at offset
`0x50000`. Read its big-endian payload size at header offset 12 and decompress
the payload after the 64-byte header with Python
`lzma.LZMADecompressor(format=lzma.FORMAT_ALONE)`. Scan that output for FDT
magic and carve using the big-endian total size at FDT offset 4. Both stock
DTBs identify as model `R98`, specify `spi-max-frequency = <10000000>`, and
define both Wi-Fi LEDs as GPIO LEDs. Their nine LED GPIO and polarity tuples
match each other, including active-high status GPIO 18, Internet GPIO 9,
LAN4 GPIO 11 and 5 GHz GPIO 5.
