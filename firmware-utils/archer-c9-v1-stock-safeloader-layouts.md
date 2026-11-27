---
name: archer-c9-v1-stock-safeloader-layouts
type: device
description: TP-Link published Archer C9 v1 stock firmware with SafeLoader tables at both 0xe50000 and 0xfb0000
learned: openwrt/firmware-utils#90, 2026-11-22
---

TP-Link's Archer C9 US v1 180125 image puts `partition-table` at
`0xe50000` and `default-mac` at `0xe40000`, matching the original
`ARCHERC9` layout in firmware-utils. US v1 210107 puts them at
`0xfb0000` and `0xf00000`. Both have a 2 MiB `os-image` at `0x40000`.
Their `file-system` entries both start at `0x240000`, with sizes
`0xc00000` and `0xcc0000` respectively.

For each vendor ZIP, the inner flash table is visible with
`unzip -p "$archive" '*.bin' | LC_ALL=C rg -a '^partition (os-image|file-system|default-mac|partition-table) base '`.
Those `partition` records give flash offsets. The separate `fwup-ptn`
records give offsets within the image payload.

[TP-Link US v1 downloads](https://www.tp-link.com/us/support/download/archer-c9/v1/#Firmware) · [180125 ZIP](https://static.tp-link.com/2018/201802/20180212/Archer_C9%28US%29_v1_180125.zip) · [210107 ZIP](https://static.tp-link.com/2021/202101/20210108/archer_c9v1_us-up-ver3-17-1-P1%5B20210107-rel55552%5D.zip)
