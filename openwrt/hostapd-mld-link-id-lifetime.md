---
name: hostapd-mld-link-id-lifetime
type: subsystem
description: AP MLD link IDs are reserved for BSS references, including BSSes outside the active-link list
learned: openwrt/openwrt#26807, 2026-11-22
verified: rg -n 'used_link_ids|hostapd_mld_ref_dec' package/network/services/hostapd/{patches,src/src/ap/ucode.c}
---

An AP MLD link ID is reserved when hostapd attaches the BSS object to
the MLD. Patch 075 sets its bit in `hostapd_bss_alloc_link_id()` before
`hostapd_bss_setup_multi_link()` stores `hapd->mld` and increments
the reference count. This happens before BSS startup or insertion in
`mld->links`. Patch 191 rejects configured IDs whose bits are already
set. The regular C destruction path uses
`hostapd_mld_ref_dec()` in `src/ap/hostapd.c` to clear the assigned
ID and drop the reference. `hostapd_bss_link_deinit()` removes the
active link and keeps the reservation for a BSS that can restart.

The OpenWrt ucode overlay has its own destruction paths in
`src/src/ap/ucode.c` for `bss.delete()` and failed `iface.add_bss()`.
Both can free a BSS that reserved an ID before joining the active-link
list. A host A/B test against the assembled hostapd 831364bf package
confirmed the lifetime by keeping two other references alive and
requesting the same configured ID after deletion, control-interface
initialization failure, and BSS setup failure.

Fault injection on the assembled 831364bf source also confirmed
that both interface allocation loops attach each BSS to its MLD before
allocating the next BSS. On a later allocation failure, `hostapd_init()`
frees the pointer array without freeing the prior BSS objects, and
`hostapd_data_alloc()` frees the prior objects directly. Both leave
the prior MLD references and ID bits set. Destroying each partial BSS
after `hostapd_mld_ref_dec()` restored ID reuse in the host fixture.

At review head 6a542e83a8, patch 601 makes `hostapd_mld_ref_dec()`
visible to the ucode overlay through `hostapd.h`. Both ucode destruction
paths call it before freeing the BSS and then run
`hostapd_cleanup_unused_mlds()`. The helper body and its IEEE 802.11be
guard match the base. An AArch64 link check with and without that option
confirmed the helper symbol exists only in the enabled build.
