---
name: cudy-oem-firmware-dtb
type: tooling
description: Cudy OEM firmware is downloadable and its board DTB extractable, which settles SUPPORTED_DEVICES, partition labels, MAC offsets and GPIO assignments for a Cudy PR
learned: openwrt/openwrt#24581, 2026-08-16
verified: curl -sL 'https://www.cudy.com/zh-cn/pages/download-center/<model>-1-0' | grep -oE 'https?://[^"]*\.zip'
---

Cudy publishes per-model firmware on `https://www.cudy.com/zh-cn/pages/download-center/<model>-1-0`.
The page HTML contains a direct CloudFront `.zip` URL whose name already carries
the internal R-number (`m_upgrade_TR3600-R126-…-sysupgrade_79962.zip`). Inside is
a single `.bin`, and it is an OpenWrt-derived sysupgrade image, so:

```sh
unzip -d oem cudy.zip
grep -a -o 'supported_devices[^}]*}' oem/*.bin | head -1
#  supported_devices":["R126"], "version": { … "board": "R126" }
```

That one line settles `SUPPORTED_DEVICES += R<n>` — the running vendor firmware's
board name is what OpenWrt's sysupgrade metadata check compares against, so the
R-number is required, not decorative.

The image also embeds FDTs. Scan for the `d0 0d fe ed` magic and carve by the
big-endian totalsize at offset 4; on the TR3600 image two hits appear, and the
one whose `model` names the R-number (`MediaTek MT7987B SPIM-NAND RFB
dual-image/R126`) is the vendor's Linux DTB for the board. `dtc -I dtb -O dts` on
it answers, for the exact board and not a sibling:

- the real partition labels and offsets (this is how the `backup` label at
  `0x100000` was confirmed as the vendor's own name rather than a mislabelled
  `u-boot-env`);
- the MAC layout — vendor uses `mtd-mac-address = <&bdinfo 0xNNNN>` plus
  `mtd-mac-address-increment`, which maps straight onto OpenWrt's
  `<&macaddr_bdinfo_NNNN N>`;
- LED / button / fan / PHY-reset GPIO numbers;
- which GMAC is LAN vs WAN, via the `hnat` node's `mtketh-wan` / `mtketh-lan`.

Caveat that decides whether a difference is a finding: Cudy ships the MediaTek
reference DTS with their board patched into it, so a node that also exists
unchanged in `target/linux/mediatek/dts/mt7987a-rfb.dts` (or the matching
`.dtso`) proves nothing. Diff the vendor node against the RFB first; only what
Cudy *added or enabled* is board-specific evidence.

See also [[mt7987-target-conventions]].
