---
name: mt76-mcu-skb-panic-not-kernel
type: subsystem
description: An `skb_under_panic` in `mt76_connac2_mcu_fill_message` means `mt76_mcu_ops.headroom` was 0 at alloc — a value entirely inside the mt76 package, so a kernel point-release bump cannot cause it; the crash also predates any eeprom/nvmem read
learned: openwrt/openwrt#24800, 2026-08-23
verified: git --git-dir=$HARNESS/linux.git diff --name-only v6.18.44..v6.18.46 -- drivers/net/wireless net/mac80211 net/wireless net/core/skbuff.c include/linux/skbuff.h   # empty
---

A "your kernel bump panics my filogic board" report with this trace is almost
always *not* the bump:

```
skb_under_panic: len:68 put:64 head:… data:… tail:0x4 end:0x140
mt76_connac2_mcu_fill_message  [mt76_connac_lib]
mt76_mcu_skb_send_and_get_msg  [mt76]
mt76_mcu_send_and_get_msg      [mt76]
mt76_connac_mcu_patch_sem_ctrl [mt76_connac_lib]
mt7915_mcu_init_firmware       [mt7915e]
```

Read the numbers rather than the symbol names:

- `put:64` is `sizeof(struct mt76_connac2_mcu_txd)`, which `mt76_connac2_mcu_fill_message()`
  pushes, and which is *also* `mt7915_mcu_ops.headroom` (`mt7915/mcu.c`,
  `mt7915_mcu_init()`), so a correctly allocated skb has exactly enough room.
- `tail:0x4` with a 4-byte payload means `skb_reserve(skb, ops->headroom)` in
  `__mt76_mcu_msg_alloc()` (`mcu.c`) reserved **nothing** — `ops->headroom` read as 0.

Both the struct and the allocation live in `package/kernel/mt76`, so the first check
is the pin: `grep PKG_SOURCE_VERSION package/kernel/mt76/Makefile` at the reporter's
base commit and at the PR's. If it is unchanged, the kernel is not the variable, and
a stale `build_dir` mt76 is the thing to rule out first.

The mt76 source is in the download cache
(`/home/hauke/openwrt/dl/mt76-<date>~<sha>.tar.zst`) — extract it and read the actual
functions instead of recalling them; the field order of `struct mt76_mcu_ops`
(`max_retry`, `headroom`, `tailroom`, then the callbacks) is what an ABI-skew theory
stands or falls on, and here it falls: a skewed reader would also see a non-NULL
`mcu_send_msg` and never reach the skb path at all.

Two facts that stop this being blamed on nvmem:

- `mt7915_init_hardware()` calls `mt7915_mcu_init()` at `mt7915/init.c:876` and
  `mt7915_eeprom_init()` only at `:880`, so the panic happens before any nvmem cell
  is read. See [[nvmem-fixed-layout-is-a-layout-driver]] for what the nvmem change actually does reach, and [[wifi-scripts-ucode-config-flow]] for the other end of the wifi stack.
- `Failed to find NVMEM device` in an OpenWrt boot log is **not** the kernel nvmem
  subsystem. It is `fw_printenv` — u-boot `tools/env/fw_env.c:1801` — reacting to a
  missing `/etc/fw_env.config`, and it appears on boards that simply have no
  `uboot-envtools` arm.

The generic form of the check, for any "bump broke subsystem X" report:
`git --git-dir=$HARNESS/linux.git diff --name-only vA..vB -- <subsystem paths>`.
For 6.18.44→.46 that is empty for the whole wireless stack and for `skbuff`, which
settles it in one command.
