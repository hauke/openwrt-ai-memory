---
name: netifd-ucode-device-set-type-strict
type: subsystem
description: netifd's ucode `device_set()` silently drops a wrongly typed value (multicast_to_unicast/external must be integers, the rest booleans). Also covers the AP-port m2u/hairpin defaults, which match 24.10, and which `parse_bool()` wireless.uc really imports.
learned: openwrt/openwrt#25724, 2026-10-08
verified: git -C <repos>/netifd show <pin>:ucode.c | sed -n '/^uc_netifd_device_set/,/^}/p'; git -C <repos>/netifd show <pin>:system-linux.c | sed -n '/^system_bridge_set_wireless/,/^}/p'
---

**`uc_netifd_device_set()` (netifd `ucode.c`) type-checks every key and ignores
mismatches without an error.** `prop_get(obj, name, type)` returns NULL when
`ucv_type() != type`, and the setter is then skipped.

- Read as `UC_INTEGER`: `external` and `multicast_to_unicast`. For the latter, a
  negative value *clears* `DEV_OPT_MULTICAST_TO_UNICAST`.
- Read as `UC_BOOLEAN`: `check_vlan`, `isolate`, `wireless`, `wireless_isolate`,
  `wireless_proxyarp` and `wireless_ap`.

This holds at both the 25.12 pin `cbb83a18` and master `06d06c8`. It has been the case
since netifd `d9f2dd2` ("wireless: replace with ucode scripts"). The caller is
`handle_link()` in wifi-scripts `files/lib/netifd/wireless-device.uc` (`files/`, so it is
installed with or without `WIFI_SCRIPTS_UCODE`). From `96fa769937` (2025-08-02) it passed
`multicast_to_unicast` as a boolean. That made an explicit `'0'` a no-op until
`dc33d7bcb111` on `main`. When a new `dev_data` key appears, check its type against this
list. A wrongly typed value fails silently and passes every test that only sets the
default.

**AP-port defaults (`system_bridge_set_wireless()`, `system-linux.c`):**
- `mcast_to_ucast = dev->wireless_ap` unless the port has its own `DEV_OPT` flag.
- The bridge device's `multicast_to_unicast 0` applies only when the port has no flag
  of its own.
- `hairpin = mcast_to_ucast || wireless_proxyarp`, and `wireless_isolate` forces hairpin
  off. An explicit m2u `0` therefore also turns hairpin off.

24.10 (netifd `7901e66c`, C `wireless.c`) behaves the same. An unset option becomes `-1`
→ flag cleared → `wireless_ap` → 1, and an explicit `0` was honoured. So a report saying
"24.10 defaulted to 0 when unset" (#23399's premise) is wrong. Only the explicit-`0` case
regressed in 25.12.

**The `parse_bool()` that `wireless.uc` imports as `./utils.uc` is OpenWrt's
`package/network/config/netifd/files/lib/netifd/utils.uc`.** It is not netifd's
`examples/utils.uc`, which is not installed: `Package/netifd/install` copies `./files/*`.
On 25.12 it maps only `"1"/"true"` → true and `"0"/"false"` → false. Anything else
(`yes`, `on`, …) becomes `null`, and `!= null` guards then skip the option. `main`'s
`762c707df2` (2026-10-03, not on 25.12) also accepts JSON `true/false/1/0`. On 25.12,
service-injected wifi-iface configs (`service get_data type wifi-iface`) bypass
`parse_attribute_list()` entirely, so their values arrive raw.

See also [[wifi-scripts-ucode-config-flow]] and [[backport-check-changed-line-dependencies]].
