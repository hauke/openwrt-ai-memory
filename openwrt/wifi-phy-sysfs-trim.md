---
name: wifi-phy-sysfs-trim
type: subsystem
description: PHY sysfs MAC is macaddress with a newline; pinned 25.12 ucode trim preserves null reads
learned: openwrt/openwrt#25939, 2026-10-29
---

In backports-6.18.55, net/wireless/sysfs.c exposes `macaddress` (not `macaddr`) from `wiphy.perm_addr` using `SHOW_FMT`, which appends a newline. OpenWrt's mac80211 patch `subsys/120-cfg80211_allow_perm_addr_change.patch` makes it writable without changing that read format. Verified by reading the cached tarball and patch.

At 25.12's ucode pin `85922056ef7abeace3cca3ab28bc1ac2d88e31b1`, `uc_trim_common()` in lib.c returns NULL for non-string input and defaults to trimming space/tab/CR/LF. Thus wrapping fs.readfile in trim preserves null on failed reads. Verified with `git -C /home/hauke/openwrt/openwrt-harness/harness/repos/ucode show 85922056:lib.c`.
