---
name: iptime-crc32-ax3000-oem-header
type: subsystem
description: AX3000plus and AX3000Q stock images share the 56-byte iptime-crc32 header layout and have distinct model IDs
learned: openwrt/firmware-utils#89, 2026-11-22
verified: git show upstream/master:src/iptime-crc32.c | sed -n '38,105p'
---

The ipTIME stock 15.36.6 AX3000plus and AX3000Q images start with the
NUL-terminated model fields `ax3000p` and `ax3000q`, respectively. Both
have 56-byte headers, and the little-endian length at offset `0x30` equals
the file size minus 56. The little-endian CRC at offset `0x34` matched
`zlib.crc32(header_with_crc_field_zeroed + payload) ^ 0xffffffff` on
both images. This matches the existing `iptime-crc32` checksum path.

[ipTIME's 15.36.6 release page](https://iptime.com/support/downloads/27469?dftid=427)
links the two tested binaries, `ax3000p_ml_15_366.bin` and
`ax3000q_ml_15_366.bin`.
