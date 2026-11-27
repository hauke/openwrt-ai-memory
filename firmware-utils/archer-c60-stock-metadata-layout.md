---
name: archer-c60-stock-metadata-layout
type: device
description: TP-Link Archer C60 stock support-list and adjacent metadata flash boundaries differ by revision
learned: "openwrt/firmware-utils#93, 2026-11-22"
verified: "tplink-safeloader -i <extracted stock .bin> for each linked TP-Link archive"
---

TP-Link's Canadian Archer C60 stock images report these flash entries in
SafeLoader's `[Partition table]` output. Each pair is offset and length.

| Stock build | support-list | Next entry | profile | default-config |
| --- | --- | --- | --- | --- |
| v1 160919 | `0x11500 + 0x100` | `device-id 0x11600 + 0x100` | `0x11700 + 0x3900` | `0x15000 + 0x4000` |
| v2 210406 | `0x7d9600 + 0x100` | `extra-para 0x7d9700 + 0x100` | `0x7d9800 + 0x3000` | `0x7dc800 + 0x3000` |
| v3 191106 and 201231 | `0x7d9600 + 0x200` | `extra-para 0x7d9800 + 0x100` | `0x7d9900 + 0x3000` | `0x7dc900 + 0x2900` |

The stock images carry `profile` and `default-config` payloads. Stock
v2 and v3 carry 11-byte `extra-para` payloads. TP-Link v3 build 260206
uses the same flash offsets as the listed Canadian v3 builds and has a
`0x2f08`-byte `profile` payload. [v1 160919](https://static.tp-link.com/Archer_C60%28CA%29_V1_160919_1478850722470z.zip) · [v2 210406](https://static.tp-link.com/upload/firmware/2022/202202/20220209/Archer%20C60%28CA%29_V2_210406.zip) · [v3 191106](https://static.tp-link.com/2019/201912/20191230/Archer%20C60%28CA%29_v3_191106.zip) · [v3 201231](https://static.tp-link.com/2021/202101/20210121/Archer%20C60%28CA%29_V3_201231.zip) · [v3 260206](https://static.tp-link.com/upload/firmware/2026/202602/20260209/Archer%20C60_V3_260206.zip)
