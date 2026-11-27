---
name: tplink-safeloader-support-list-size
type: subsystem
description: SafeLoader compares the full serialized support-list length with the flash allocation
learned: "openwrt/firmware-utils#93, 2026-11-22"
verified: "git show upstream/master:src/tplink-safeloader.c | rg -n -A 12 'meta_header \\{|^static struct image_partition_entry (init_meta_partition_entry|make_support_list)'"
---

SafeLoader serializes `support-list` as an 8-byte metadata header, the
`strlen(support_list)` text bytes, and a single trailer byte if
`meta_partition_should_pad(part_trail)` is true. A `part_trail` of
`0x00` emits one byte. `put_partitions()` checks the full serialized
length against the flash allocation during factory image generation.
The four-entry Archer C60 lists are 274 text bytes and 283 serialized
bytes.
