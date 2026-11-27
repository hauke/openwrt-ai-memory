---
name: archer-ax23v-jp-oem-safeloader
type: device
description: Archer AX23V JP stock images use three default-config partitions and store the version text at tplink offset 0x30811
learned: openwrt/openwrt#26171, 2026-11-22
verified: tplink-safeloader -i <unpacked TP-Link JP firmware .bin>
---

TP-Link's Archer AX23V JP v1 firmware versions 1.0.1 (230711), 1.0.4
(241225), and 1.0.6 (250918) all list these flash partitions in the
SafeLoader partition table:

| Name | Base | Length |
| --- | --- | --- |
| os-image | 0x040000 | 0x380000 |
| file-system | 0x3c0000 | 0xbe0000 |
| default-mac | 0xfa0000 | 0x00200 |
| default-config | 0xfb0000 | 0x06000 |
| ap-def-config | 0xfb6000 | 0x05000 |
| re-def-config | 0xfbb000 | 0x05000 |
| soft-version | 0xfe0800 | 0x00100 |
| radio | 0xff0000 | 0x10000 |

The 1.0.6 image lists Archer AX1800 2.0 JP, Archer AX23V 1.0 JP and KR,
and Archer AX1800W 2.0 JP. These are stock image declarations.

The host tool's `-i` output distinguishes the payload index (offsets
within the file) from the flash partition table. Extracting with
`tplink-safeloader -x <image> -d <dir>` and reading `soft-version`
shows that the first version digit follows an 8-byte header and the
9-byte `soft_ver:` prefix. For a DTS grouping the flash from
`0xfb0000` as `tplink`, the digit is at relative offset
`0xfe0800 + 0x11 - 0xfb0000 = 0x30811` (198673).

[TP-Link JP downloads](https://www.tp-link.com/jp/support/download/archer-ax23v/)
