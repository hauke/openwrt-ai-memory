---
name: nec-ix2106-stock-rap-records
type: device
description: NEC IX2106 stock RAP header boundary and record CRC in releases 10.8.24 and 10.9.35
learned: openwrt/firmware-utils#88, 2026-11-22
---

NEC's IX2106 RAP files for 10.8.24 and 10.9.35 start with `03 00`
followed by a big-endian 32-bit length. Offset `6 + length` is
`0x460` in both files and begins the first `02 8c` record. The bytes
`ac ce ac ce 88 88 88 88 01 00 00 00 15` immediately precede that record.

The trailing big-endian CRC32 matches a calculation from the first record
through the 10-byte entry record immediately before the checksum, using
polynomial `0x04c11db7`, initial value zero, no bit reflection and no final
XOR. The computed values are `5be88359` for 10.8.24 and `0d5c6fda` for
10.9.35. These are observations about the distributed files.

The ZIP links are on [NEC's IX2106 download page](https://jpn.nec.com/univerge/ix/Download/ix2106/index.html).
The downloads worked with `curl -fsSL -A 'Mozilla/5.0' -e` set to that
download page and `?download=1` appended to the ZIP URLs. Use
`unzip -p archive.zip '*.rap'` to extract the RAP.
