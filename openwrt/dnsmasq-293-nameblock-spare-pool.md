---
name: dnsmasq-293-nameblock-spare-pool
type: subsystem
description: dnsmasq 2.93 reload fix bounds nameblock searches and recycles freed blocks by index
learned: openwrt/openwrt#26040, 2026-10-29
---

In the dnsmasq 2.93 source with OpenWrt main commit `0dfc92701ba0eb7c5438c728a8be11420c152a90` applied, `store_name()` searches at most ten active nameblocks. `free_names(index)` unlinks matching blocks to `nameblock_spare`; `UID_NONE` releases all active blocks. Allocation from the spare pool resets both `index` and `last`, so stale allocation metadata is not reused. This was checked in the assembled source after replaying the complete package patch series against the cached 2.93 tarball with `patch -p1 -F0`; all four patches applied without fuzz or offsets.
