---
name: archer-ax23v-jp-stock-metadata
type: device
description: All five Archer AX23V JP v1 stock releases share the three configuration entries and extra-para bytes
learned: openwrt/firmware-utils#86, 2026-11-22
verified: tplink-safeloader -i stock.bin
---

The Archer AX23V JP v1 stock archives for 1.0.1 (230711), 1.0.2 (240429),
1.0.3 (240924), 1.0.4 (241225) and 1.0.6 (250918) all include these
entries in the embedded flash table.

| Entry | Base | Size |
| --- | --- | --- |
| `default-config` | `0xfb0000` | `0x6000` |
| `ap-def-config` | `0xfb6000` | `0x5000` |
| `re-def-config` | `0xfbb000` | `0x5000` |

The `extra-para` bytes are `00 00 00 02 00 00 00 00 01 00 00` in all
five files. The first two releases list two support tuples (AX23V 1.0 JP
and AX1800 2.0 JP). Builds 240924 and 241225 add AX23V 1.0 KR. Build
250918 adds AX1800W 2.0 JP.

[TP-Link JP downloads](https://www.tp-link.com/jp/support/download/archer-ax23v/) · [AX23V JP stock version metadata](../openwrt/archer-ax23v-jp-oem-safeloader.md)
