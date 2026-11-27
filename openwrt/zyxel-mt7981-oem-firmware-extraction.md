---
name: zyxel-mt7981-oem-firmware-extraction
type: tooling
description: A Zyxel MT7981 AP's OEM `.bin` is an outer FIT whose `compat-models` property is the model-ID list a filogic factory recipe must reproduce; it also holds the stock flash script (= partition table), and its `ubi` image splits into a kernel FIT with the board DTB and a squashfs that carries port names and the MAC scheme — no ubireader needed
learned: openwrt/openwrt#25506 (Zyxel WAX300H), 2026-10-05
verified: dtc -I dtb -O dts 712ACHF0C0.bin | grep compat-models  →  [84 e1 ff ff ff ff ff ff ff ff] (WAX300H_7.12(ACHF.0)C0.zip)
---

The firmware zip links are listed on
`https://www.zyxel.com/global/en/support/download?model=<model>` (grep for
`download.zyxel.com/<MODEL>/firmware/…zip`). The `.bin` inside is a plain FDT, so the
whole verification runs offline in about two minutes.

1. **Model ID.** Run `dtc -I dtb -O dts <fw>.bin` and read the root
   `compat-models = [..]` property. It is always 10 bytes, padded with `ff`, and it has
   to equal what `Build/zyxel-fit-filogic` (filogic) or `Build/zyxel-nwax10ax-fit`
   (qualcommax) generates.
   - Read directly from an OEM image: WAX300H `84 e1`.
   - Taken from the tree only: NWA50AX Pro `80 e1` and NWA90AX Pro `81 e1` (filogic),
     NWA110AX `59 e1` and NWA210AX `5c e1` (ipq807x).
2. **Partition table.** Pull the FIT's `/images/*/data` out with python `libfdt`
   (it is available). The `script` image is the stock U-Boot flash script, and its
   `nmbm nmbm0 erase <off> <size>` lines are the full partition map.
3. **`ubi` image → volumes, without ubireader** (it is not installed).
   - Walk the image in 128 KiB PEBs.
   - The EC header (`UBI#`) has `vid_hdr_offset` and `data_offset` at bytes 16–24.
   - The VID header (`UBI!`) has `vol_id` and `lnum` at bytes 8–16.
   - Volume names live in vol `0x7fffefff`: 172-byte records, `name_len` at byte 14,
     name from byte 16.
   - Concatenate each volume's LEBs by `lnum`. That gives `kernel`, a FIT containing
     `fdt-1`, and `rootfs`, a squashfs that `unsquashfs` handles.
4. **The board DTB is shared across Zyxel's MT7981 APs.**
   - Its compatible is the generic `mediatek,mt7981-spim-snand-2500wan-gmac2-rfb`.
   - It carries both the NWA50AX Pro's GPY211 `phy@5` (reset GPIO12) and an MT7531.
   - The `zy_platform_gpios` node, with a `feature-en` flag per line, is what tells you
     which lines are live on *this* model. `gpio-keys/wps` on GPIO0 is a leftover from
     the RFB reference design.
5. **Port names and MACs, from the rootfs.**
   - `etc/zyxel/conf/__system_default.xml` maps `PORTn` to the names printed on the case;
     the DTB maps switch `port@N` to `PORTn`.
   - **Don't read `etc/init.d/zld-initial-net` as a per-port MAC scheme.** It is
     generic: it writes base+i to `eth0..eth3`. The stock kernel (5.4, DSA `mt7530.c`)
     names the switch ports after their DT labels (`PORT1..4`, `dsa2.c` reads
     `"label"`). On a single-GMAC board, only the conduit `eth0` therefore gets the
     base MAC.
   - The `PORTn` nodes have no MAC, so they copy the conduit's address at probe time
     (`eth_hw_addr_inherit`), before that script runs. The stock DTB has no `aliases`,
     so U-Boot can't patch a MAC in either.
   - The Wi-Fi MACs come out of ZLD binaries (`/tmp/slot{0,1}_mac`, consumed by
     `etc/wlan/apply_vap_mac.sh`). Ask for a stock `/sys/class/net/*/address` dump
     instead of inferring them.
   - The SPI-NAND `spi-cal-*` properties can be compared byte for byte with `fdtget -t bx`.
     Stock writes the bus width as `spi-{tx,rx}-buswidth` (SDK spelling, ignored by
     mainline `of_spi_parse_dt()`), so a port must use `spi-{tx,rx}-bus-width`.
6. **Wi-Fi calibration is not in the board DTB.** The stock driver is MediaTek's SDK
   driver (`wbsys`, no nvmem cells), and its only `calibration-data` cell is the
   thermal sensor's efuse cell. The EEPROM location is in
   `etc/wireless/l1profile.dat`: `INDEX0_EEPROM_offset=0x0`,
   `INDEX0_EEPROM_size=0xA0000`, and `E2pAccessMode=2` (flash) in
   `mediatek/mt7981*.dat`. That gives the region but not the eeprom/precal split, and
   the update image never contains `Factory`, so the cell layout can't be checked
   offline.

Related fact: adding a board arm to
`package/utils/zyxel-bootconfig/files/95_apply_bootconfig` (a `/lib/preinit` hook)
did not bump `PKG_RELEASE` in f0445746f6 (NWA50AX Pro), the one earlier board
addition.

See also [[cudy-oem-firmware-dtb]] (the same idea for Cudy) and
[[image-recipe-device-vars-verification]].
