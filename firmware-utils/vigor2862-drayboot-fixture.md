---
name: vigor2862-drayboot-fixture
type: tooling
description: The published Vigor 2862 factory image round-trips byte for byte through draytek-drayboot with default region sizes
learned: openwrt/firmware-utils#85, 2026-11-22
verified: 'sha256sum "$SCRATCHPAD/pr85-vigor2862-factory.bin" "$SCRATCHPAD/pr85-vigor2862-rewrapped.bin"'
---

The published Vigor 2862 factory image round-trips byte for byte with the default regions of `draytek-drayboot`. The reference and rewrapped images both had SHA-256 `4f740d54f440e967a2894084a7669aebc03def9c4bdf9f1946b6c2757d9dc265`. [Pinned factory image](https://github.com/gregd72002/Vigor2862-owrt/blob/d8a745b0ecd40e9032f622ccf5073f4b5379d038/openwrt-lantiq-xrx200-draytek_vigor2862-squashfs-factory.bin)

For the comparison, the `-u` input was 512 KiB from file offset `0x100`. The `-k` input was the legacy uImage at `0x100000`, with length 64 plus the big-endian 32-bit payload size at `0x10000c`. The `-r` input was the slice from `0x500000` through the byte before the four-byte checksum footer.
