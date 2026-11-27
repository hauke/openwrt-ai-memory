---
name: iptime-be5100plus-stock-header
type: device
description: The ipTIME BE5100plus 16.00.8 stock header uses be5100p, payload offset 0x38, and version offset 0x24
learned: openwrt/firmware-utils#91, 2026-11-22
verified: >-
  python3 -c 'import pathlib, struct, sys, zlib;
  data = pathlib.Path(sys.argv[1]).read_bytes();
  size, crc = struct.unpack_from("<II", data, 0x30);
  assert data[:8] == b"be5100p\0" and data[8:16] == bytes(8) and data[0x24:0x2c] == b"16_008\0\0";
  assert len(data) == 0x38 + size;
  assert crc == (zlib.crc32(data[:0x34] + bytes(4) + data[0x38:]) ^ 0xffffffff)'
  "$SCRATCHPAD/be5100p_ml_16_008.bin"
---

The ipTIME BE5100plus stock image `be5100p_ml_16_008.bin` records the
model at `0x00`, version `16_008` at `0x24`, and little-endian payload
length and CRC at `0x30` and `0x34`. Its payload starts at `0x38`. The
stored CRC matches the bitwise complement of Python's `zlib.crc32`
over the full image with the four checksum bytes zeroed. Rewrapping
the extracted payload with `iptime-crc32 be5100p` at `ce130b5ccb`
changed only the version bytes and the CRC.

The verification command uses the file from the vendor's 16.00.8
release, with SHA-256
`b36de2badb94fc9f11ec49d438fdbe8e6995bfe749c07fca30709905791f0b42`.
[ipTIME release](https://iptime.com/support/downloads/27833?dftid=1025)
