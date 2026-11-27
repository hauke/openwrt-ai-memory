# Review memory — firmware-utils

What earlier reviews of `firmware-utils` worked out and this one should not have to work
out again. One line per note below; the note itself is the file it links to.

Read the lines first, then open the notes whose description matches what the
pull request touches. Add to it at the end of a review.

The rules — what earns a note, the frontmatter, when to delete one — are in
`skills/openwrt-pr-review/references/memory.md`. They are not repeated here on
purpose: this file is writable and that one is not.

## Notes

<!-- one line per note, newest anywhere: - [slug](slug.md) — type — description -->

- [tplink-safeloader-firmware-split](tplink-safeloader-firmware-split.md) — subsystem — SafeLoader splits a firmware entry into kernel and root filesystem using absolute flash offsets
- [tl-wpa7510-v2-eu-stock-layout](tl-wpa7510-v2-eu-stock-layout.md) — device — TP-Link TL-WPA7510 v2 EU stock support-list tuple and flash boundaries

- [jboot-checksum-all-ones-byte-order](jboot-checksum-all-ones-byte-order.md) — false-positive — The all-ones JBOOT checksum test for an even-length buffer is byte-order invariant

- [mkdlinkfw-file-size-narrowing](mkdlinkfw-file-size-narrowing.md) — subsystem — mkdlinkfw-lib narrows st_size to uint32_t before returning it to callers
- [ptgen-gpt-type-selection](ptgen-gpt-type-selection.md) — subsystem — ptgen carries the hexadecimal -t type across partitions and lets a named -T type override it for one GPT entry

- [iptime-be5100plus-stock-header](iptime-be5100plus-stock-header.md) — device — The ipTIME BE5100plus 16.00.8 stock header uses be5100p, payload offset 0x38, and version offset 0x24
- [iptime-crc32-ax3000-oem-header](iptime-crc32-ax3000-oem-header.md) — subsystem — AX3000plus and AX3000Q stock images share the 56-byte iptime-crc32 header layout and use distinct model IDs
- [tplink-safeloader-rootfs-capacity](tplink-safeloader-rootfs-capacity.md) — subsystem — dynamic layouts check padded rootfs payload size in both factory and sysupgrade modes

- [tplink-safeloader-support-list-size](tplink-safeloader-support-list-size.md) — subsystem — SafeLoader compares the full serialized support-list length with the flash allocation
- [archer-c60-stock-metadata-layout](archer-c60-stock-metadata-layout.md) — device — TP-Link Archer C60 stock support-list and adjacent metadata flash boundaries differ by revision
- [archer-c9-bcm53xx-safeloader-upgrade](archer-c9-bcm53xx-safeloader-upgrade.md) — subsystem — Archer C9 v1 bcm53xx sysupgrade consumes the factory-format SafeLoader image and leaves the on-flash table in place
- [archer-c9-v1-stock-safeloader-layouts](archer-c9-v1-stock-safeloader-layouts.md) — device — TP-Link published Archer C9 v1 stock firmware with SafeLoader tables at both 0xe50000 and 0xfb0000

- [h3c-nx30-r005-qsdk-web-header](h3c-nx30-r005-qsdk-web-header.md) — device — The mirrored NX30 R005 web image has a 160-byte H3C header and counts trailing zero padding in its declared payload length and checksum
- [archer-ax23v-jp-stock-metadata](archer-ax23v-jp-stock-metadata.md) — device — All five Archer AX23V JP v1 stock releases share the three configuration entries and extra-para bytes
- [vigor2862-drayboot-fixture](vigor2862-drayboot-fixture.md) — tooling — published Vigor 2862 factory image round-trips byte for byte with the default draytek-drayboot regions
- [nec-ix2106-stock-rap-records](nec-ix2106-stock-rap-records.md) — device — NEC IX2106 stock RAP header boundary and record CRC in releases 10.8.24 and 10.9.35
- [bundled-md5-buffer-alignment](bundled-md5-buffer-alignment.md) — subsystem — Bundled MD5 casts full-block input to a word pointer on x86 and VAX
- [openwrt-squashfs-rootfs-padding](openwrt-squashfs-rootfs-padding.md) — false-positive — OpenWrt's shared SquashFS rootfs recipe passes -nopad
- [tplink-safeloader-soft-version-sysupgrade](tplink-safeloader-soft-version-sysupgrade.md) — subsystem — CPE710 v2 includes soft-version in its raw sysupgrade image
- [tplink-safeloader-info-compat-level](tplink-safeloader-info-compat-level.md) — false-positive — tplink-safeloader -i can print a compatibility level for a 12-byte payload with no such field
