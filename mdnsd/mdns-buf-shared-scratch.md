---
name: mdns-buf-shared-scratch
type: subsystem
description: mdns_buf is one shared 8 KiB scratch buffer; a "stale bytes leak" claim must name the writer that ran immediately before
learned: openwrt/mdnsd#37, 2026-10-04
verified: grep -n 'mdns_buf' *.c; sed -n '/^service_reply_single/,/^}/p' service.c
---

`uint8_t mdns_buf[MDNS_BUF_LEN]` (util.c, 8 KiB) is reused as scratch by
several unrelated paths: `cache_answer()` (as `rdata_buffer`, for PTR/SRV
`dn_expand()` and the TXT copy), `service_add_ptr()` / `service_add_srv()`
(`dn_comp()` of the rdata), and the ubus browse handler (`buffer`).

Before accepting "bytes left in mdns_buf from another host leak out", find the
write that *actually* runs just before the read. Example:
`service_add_srv()` has exactly one caller, `service_reply_single()`, which calls
`service_add_ptr()` first, and that `dn_comp()`s the instance name into
`mdns_buf[0..]`. musl's `dn_comp()` checks space/length before writing and on
success writes the whole name, so un-initialised SRV priority/weight carry the
first 4 bytes of the instance's own encoded name (already in the same packet),
not foreign data. Foreign content survives only if that preceding write fails.

Related: [[dns-packet-892-byte-cap]].
