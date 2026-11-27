---
name: ipq-wifi-overlay-board-files
type: false-positive
description: ipq-wifi installs board files through rootfs-overlay, so retaining the default ath10k-board package does not cause a file ownership collision
learned: openwrt/openwrt#25511, 2026-10-29
verified: sed -n '190,200p' package/firmware/ipq-wifi/Makefile; sed -n '360,375p' package/base-files/files/lib/functions.sh; rg -n 'install-overlay|rootfs-overlay' include/package-pack.mk
---

The generated ipq-wifi packages define `/install-overlay`, not `/install`, for their board-2.bin payloads. `include/package-pack.mk` stages this under `rootfs-overlay`, and `default_postinst` in `package/base-files/files/lib/functions.sh` copies that directory onto the installed root and removes it. The override therefore does not claim the default firmware package's board-2.bin path directly. Keeping `ath10k-board-qca4019` alongside an ipq-wifi override is intentional and does not require a negative DEVICE_PACKAGES entry merely to avoid a file conflict.
