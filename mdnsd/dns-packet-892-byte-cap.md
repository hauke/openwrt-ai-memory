---
name: dns-packet-892-byte-cap
type: subsystem
description: dns_packet_add_name() reserves MAX_NAME_LEN (8096) of the 8988-byte pkt.data, so every record add fails once pkt_len > ~892
learned: openwrt/mdnsd#37, 2026-10-04
verified: grep -n 'MAX_NAME_LEN\|data\[9000' dns.h dns.c
---

The outgoing packet in dns.c is `pkt.data[9000 - sizeof(struct dns_header)]`
(12-byte header, so 8988 bytes). `dns_packet_add_name()` calls
`dns_packet_tail(MAX_NAME_LEN)` with `MAX_NAME_LEN = 8096` before `dn_comp()`,
so `dns_packet_record_add()` returns NULL for *any* further question or answer
once `pkt_len > 892` — far below the 9000-byte mDNS limit, and a DNS name is at
most 255 bytes.

The limit is on where a record *starts*: the record that crosses byte 892 is
still accepted in full (up to ~8 KB of data), only the ones after it fail. So it
bites packets with *many* records: >~32 A/AAAA for one interface in
`dns_reply_a()`, ~30 services in the `_services._dns-sd._udp.local` reply, 16
queued questions with long names. A large TXT alone does not: each
`service_reply_single()` packet holds one service. After the NULL check in
`dns_packet_answer()` the effect is silent truncation, not a crash. Before
`ca9b8765aea3` ("dns: rework packet API") answers went into a growable
`blob_buf` and could not hit this.

Trap for any fix that just shrinks the reservation: `dns_packet_record_add()`
calls `dn_comp()` (which, in musl, writes the name *and* appends its offset to
`dnptrs` on success) *before* `dns_packet_tail(len + data_len)` checks the
data. If that check fails, `pkt_len` is not advanced but `dnptrs` keeps the
uncommitted offset; the next record is written at the same offset and can be
compressed against it, producing a pointer to itself. Today this needs
data_len > ~7800; with a small reservation it happens at every full packet.
A safe fix passes `dn_comp()` `space - data_len` so it fails before writing.

Related: [[mdns-buf-shared-scratch]].
