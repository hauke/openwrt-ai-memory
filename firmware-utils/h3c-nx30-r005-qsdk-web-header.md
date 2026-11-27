---
name: h3c-nx30-r005-qsdk-web-header
type: device
description: The mirrored NX30 R005 web image has a 160-byte H3C header and counts trailing zero padding in its declared payload length and checksum
learned: openwrt/firmware-utils#87, 2026-11-22
verified: xxd -l 180 nx30-r005.bin
---

The mirrored NX30 R005 web image starts with `H3C_+k`. The payload begins at `0xa0` with FIT magic `d00dfeed`. The length from `0x40` to EOF is stored little-endian at `0x3c` and big-endian at `0x44`. The big-endian 32-bit words from `0x40` to EOF sum to `0xffffffff` modulo 2³².

In this image, the payload length at `0x50` is `0x1deff60`, while the FIT totalsize is `0x1dea638`. The `0x5928` bytes beyond the FIT totalsize are all zero. Repacking the bytes from `0xa0` to EOF with version `NX30V100R005`, internal version `D009`, and timestamp `1638279467` reproduced the entire image byte for byte.

Source SHA-256 `e88299f597336a4dd0279d532c85e0ac5d1f19cd65c12350849511a3713a97f2`. [Pinned mirror of NX30V100R005.bin](https://github.com/Lenoud/h3c-magic-nx30-firmware-port/blob/52a01c658b8724fe17048cdf688b41ab591ce010/NX30V100R005.bin)
