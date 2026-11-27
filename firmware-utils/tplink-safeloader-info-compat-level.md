---
name: tplink-safeloader-info-compat-level
type: false-positive
description: tplink-safeloader -i can print a compatibility level for a 12-byte payload with no such field
learned: openwrt/firmware-utils#79, 2026-11-22
verified: git show upstream/master:src/tplink-safeloader.c | rg -n 'if \(data_len >= offsetof\(struct soft_version, compat_level\)\)'
---

The `-i` compatibility-level check in `dcf2ab2` compares the payload length with the field offset (12) before accessing the 4-byte word. A generated CPE710 v1 factory image declared a 12-byte payload and `-i` still printed a compatibility level. For numeric metadata, the first big-endian word in the 8-byte partition header is the declared payload length. Compatibility level starts at payload offset 12 and requires at least 16 payload bytes.
