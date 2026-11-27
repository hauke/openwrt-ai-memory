---
name: jboot-checksum-all-ones-byte-order
type: false-positive
description: The all-ones JBOOT checksum test for an even-length buffer is byte-order invariant
learned: openwrt/firmware-utils#81, 2026-11-22
verified: >-
  git show upstream/master:src/mkdlinkfw-lib.c | nl -ba | sed -n '53,107p'
---

With a zero starting value and even-length input, `jboot_checksum()`
adds native-endian 16-bit words with end-around carry. Byte swapping
every word multiplies the sum by 256 modulo 65535, which preserves
whether it folds to `0xffff`. Three decoded synthetic 80-byte ZXL6
headers passed that test in both word orders. This applies to testing
for an all-ones result. The numerical checksum in general changes byte
order, and the helper's `uint16_t` loads require suitable storage and
alignment.
