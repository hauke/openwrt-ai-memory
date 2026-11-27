---
name: ath10k-calibration-variant-bdf-check
type: subsystem
description: A `qcom,ath10k-calibration-variant` in a DTS only works if linux-firmware's board-2.bin or an `ipq-wifi-<board>` package (in DEVICE_PACKAGES) carries that variant; otherwise ath10k-ct silently falls back to the Qualcomm reference BDF, so check both offline — a BDF merged into qca-wireless is not packaged until ipq-wifi/Makefile names it
learned: openwrt/openwrt#25511, 2026-10-07
verified: tar xf $DL/linux-firmware-<ver>.tar.xz --wildcards '*/ath10k/QCA4019/hw1.0/board-2.bin'; strings -n 8 board-2.bin | grep -o 'variant=[^ ]*' | sort -u ; gh api 'repos/openwrt/firmware_qca-wireless/git/trees/HEAD?recursive=1' -q '.tree[].path' | grep <board>
---

Where the board data for an ath10k radio comes from:

- `ath10k-board-qca4019` (ipq40xx `generic/target.mk` `DEFAULT_PACKAGES`) installs linux-firmware's
  `ath10k/QCA4019/hw1.0/board-2.bin`. Its PKG_VERSION is in `package/firmware/linux-firmware/Makefile`
  and the tarball is in the dl cache.
- An `ipq-wifi-<board>` package overrides that file. It exists only if
  `package/firmware/ipq-wifi/Makefile` lists `<board>` in `ALLWIFIBOARDS` *and* has a
  `generate-ipq-wifi-package` line. The device recipe must also pull it in via `DEVICE_PACKAGES`.
- The BDF files themselves live in `openwrt/firmware_qca-wireless` (default branch `main`, no
  local checkout; use `gh api …/git/trees/HEAD?recursive=1` and `…/contents/<file>?ref=<pin>`).
  A file there is inert until ipq-wifi's Makefile names it. TP-Link Deco M5's BDF
  (`953ce37a3191`, 2025-04-09) was not packaged on the base trees examined for #25511; #25905 adds the main-side packaging.

**Failure mode: silent fallback.** ath10k-ct `core.c` `ath10k_core_fetch_board_file()` (checked at
`bb84e1597474`, `ath10k-6.18/core.c` ~1880) searches the name with the variant, then without
it, then without the chip-id. The QCA4019 board-2.bin has generic `bus=ahb,bmi-chip-id=0,bmi-board-id=20`/`21`
entries, so a missing variant still brings Wi-Fi up, on Qualcomm reference board data. Nothing
fails at build or boot, so the gap only shows up by checking.

**Offline check, ~30 s:** list the variants in the branch's board-2.bin with `strings` (the IE
names are null-padded, so `strings` output carries trailing junk like `…20mmm`; parse the IEs if
exact names matter), and check `Target-Profile-Packages:` in a `DUMP=1` profile dump
([[image-recipe-device-vars-verification]]) for the `ipq-wifi-*` package. As of linux-firmware
20260910 the QCA4019 board-2.bin has 156 names: 9 generic and the rest vendor variants.

Verified in #25905 (2026-10-29): qca-wireless pin
`8818bb397fb27735ab80612cb88c874a2f153a64` contains
`board-tplink_deco-m5.qca4019` (blob
`1c54e5ee28f9097b18396ccf2beb3ace0acf09dc`). Its four board names cover
`bus=ahb,bmi-chip-id=0,bmi-board-id=20` and `21`, each with variants
`TP-Link-Deco-M5-v1` and `TP-Link-Deco-M5-v3`. The v1 and v2 DTS files
request the v1 variant; the v3 DTS requests v3. Verified by fetching the blob
at the pinned revision and inspecting its board names, and by grepping
`qcom,ath10k-calibration-variant` in all three DTS files.
