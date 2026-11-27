---
name: mt7987-target-conventions
type: subsystem
description: MT7987 board DTS facts — redundant &eth okay, the device_type-less memory stub, #pwm-cells=2, the disabled-by-default USB3 PHY and pinctrl-less uart0, the pin-group map, and which sibling to copy
learned: openwrt/openwrt#24581 and #22485, 2026-08-16; extended from #24679, 2026-08-22 and #23604, 2026-08-24
verified: grep -n -A2 'eth: ethernet@\|memory {\|#pwm-cells' target/linux/mediatek/dts/mt7987.dtsi target/linux/mediatek/dts/mt7987a.dtsi
---

Facts about `target/linux/mediatek/dts/mt7987*.dts*` that keep coming up when a
new MT7987 board lands. All checked against the tree at 6.18.

**`&eth { status = "okay"; }` is a no-op.** `eth: ethernet@15100000` in
`mt7987.dtsi` carries no `status` property at all — only its `mac@N` children are
`disabled`. Confirmed by decompiling `glinet_gl-mt3600be` / `routerich_be7200` /
`tenda_be12-pro`, which never set it and still come up enabled. Two of six boards
repeat it, so it is a droppable nit, not an error.

**The `memory` stub has no `device_type`.** Both `mt7987a.dtsi` and
`mt7987b.dtsi` declare `memory { reg = <0 0x40000000 0 0x10000000>; }` without
`device_type`, and `early_init_dt_scan_memory()` (`drivers/of/fdt.c`, the
`strcmp(type, "memory")` `continue`) skips exactly such nodes. So a board adding
its own `memory@40000000 { device_type = "memory"; … }` leaves the stub in the
compiled tree harmlessly and is the correct pattern — same shape as
`mt7987a-routerich-be7200.dts`. Do not report the surviving stub as a duplicate.

**`pwm@10048000` declares `#pwm-cells = <2>`**, yet every MT7987 board writes the
three-cell `pwms = <&pwm N 50000 0>`. The trailing flags cell is silently ignored
by `of_parse_phandle_with_args` at index 0 and the flags default to 0 anyway, so
it works; it is pre-existing across the target and not a finding.
Pin groups: `pwm0` = pin 13 (named `PWM0`), `pwm1_0` = pin 7 (shared with JTAG),
`pwm1_1` = pin 43, per the comment at `mt7987.dtsi` and `pinctrl-mt7987.c`.
The controller itself is **not upstream**: `mediatek,mt7987-pwm` is added by
`target/linux/mediatek/patches-6.18/821-add-pwm-feature-for-mt7987.patch`
(`mt7987_pwm_data`, `num_pwms = 3`), so channels 0-2 are all valid indices and a
wrong index probes fine — the symptom is a dead pin, not a probe failure. Check
that the `pwms = <&pwm N …>` index and the `groups = "pwmN…"` in the pinmux name
the *same* channel; they are declared in two different places and nothing in the
build cross-checks them.

**Do not use `mt7987a-glinet-gl-mt3600be.dts` as the model for the PCIe radio.**
Its `pcie@0,0` omits `#address-cells = <3>` / `#size-cells = <2>` and puts
`device_type = "pci"` on the endpoint `wifi@0,0`, which makes dtc emit
`reg_format` plus four `pci_bridge` warnings. The correct split — cells and
`device_type = "pci"` on `pcie@0,0`, `#address-cells = <1>` / `#size-cells = <0>`
on `wifi@0,0` for the `band@N` children — compiles clean.

Setting the cells on `pcie@0,0` but *omitting* `device_type = "pci"` there also
compiles clean (dtc's `pci_bridge` check only fires on nodes that declare it) —
confirmed on `mt7987a-glinet-gl-be10000.dts`.

**Unit addresses**: `mt7987a-hiveton-h5000m.dts`, `mt7987a-tenda-be12-pro.dts`
and `mt7987a-routerich-be7200.dts` all write `phy@15` for `reg = <15>`, which is
a decimal/hex mismatch. `phy@f` is the correct form; both spellings are in-tree
(5 × `phy@15` vs 5 × `phy@f` in `target/linux/mediatek/dts/` once #22485 fixed
its own), so precedent alone does not settle it.

**`mac-type = "xgdm"` on a `&gmacN` is dead.** No OpenWrt patch under
`target/linux/`, and no upstream code
(`git --git-dir=…/linux.git grep mac-type v6.18 -- drivers/net/ethernet/mediatek/`
is empty) reads it — it is a MediaTek SDK-ism that arrives with vendor-derived
DTS. Every in-tree mt7987 board on the internal 2.5G PHY sets only
`phy-mode = "internal"`. Likewise `phy-mode`, `interrupt-controller` and
`#interrupt-cells` written *inside* an `ethernet-phy` node: none of the three is
in `Documentation/devicetree/bindings/net/ethernet-phy.yaml`.

**`tphyu3port0` is `status = "disabled"` in `mt7987.dtsi` (line ~831).** A board
that enables `&ssusb` and stops there gets USB 2.0 only: `usb_add_hcd()` →
`usb_phy_roothub_alloc()` walks `phys` by index, `_of_phy_get()` returns
`-ENODEV` for an unavailable node (logging *"Requested PHY is disabled"*), and
`usb_phy_roothub_add_phy()` treats `-ENODEV` as "skip" and returns 0 — so the
probe succeeds and only SuperSpeed is silently missing. MT7986 is the opposite
case (upstream `mt7986a.dtsi` leaves `u3port0` with no `status`), so precedent
from an MT7986 board proves nothing here. In-tree MT7987 boards enabling
`&ssusb`: bpi-r4-lite, gl-mt3600be, hiveton-h5000m and routerich-be7200 all add
`&tphyu3port0 { status = "okay"; };`; only `mt7987a-rfb.dts` does not.
`vusb33-supply = <&reg_3p3v>` is set by 3 of those 4 but only replaces a dummy
regulator, so it is cosmetic.

**`uart0` in `mt7987.dtsi` carries no default pinctrl state**, so a board that
only flips `status` relies on the bootloader's pin mux for its console. All six
other mt7987a board DTS add `pinctrl-names = "default"; pinctrl-0 =
<&uart0_pins>;`.

**Pin-group → pin map** (from
`360-pinctrl-add-pinctrl-driver-for-mt7987-from-sdk.patch`, useful for conflict
checks): `2p5gbe_led0`=45, `2p5gbe_led1_0`=13, `2p5gbe_led1_1`=49,
`i2c0_0`=29/30, `i2c0_1`=39/40, `i2c0_2`=43/44, `pcie0_pereset`=33,
`pcie0_clkreq`=34, `pcie0_wake`=35, `pcie1_wake`=38, `emmc_45`=14..24 (the eMMC
RSTB lands on the pin named `USB_VBUS`, so such a board cannot GPIO-drive USB
VBUS), `uart0`=31/32, `GPIO_WPS`=0, `GPIO_RESET`=1. **`sd`={15,16,17,18,23,24} and
`spi0`={15,16,17,18} overlap**, and `emmc_45`={14..24} covers both — there is
exactly one `sd` group on this SoC, so a board that muxes `sd_pins_default` onto
`mmc0` cannot reach the SPI-NOR at the same time. That is why an SD-booting
MT7987 board legitimately describes no `&spi0` at all, and why "read the
per-device MAC from the NOR at runtime" is not implementable in such an image. The 2.5G PHY selects its LED
pins itself via `devm_pinctrl_get_select(dev, "i2p5gbe-led")` in `mtk-2p5ge.c`,
which is why that state is *not* named `default`.

**Compiling a board DTS here takes ~30 s** — the full patch series is *not*
needed, only headers:

```sh
tar xf /home/hauke/openwrt/dl/linux-6.18.37.tar.xz -C "$SP" \
    --wildcards 'linux-6.18.37/include/dt-bindings/*' \
                'linux-6.18.37/include/uapi/linux/input-event-codes.h'
# dt-bindings/input/linux-event-codes.h is a symlink into include/uapi — extract both
filterdiff -i '*/include/dt-bindings/*' \
  target/linux/mediatek/patches-6.18/361-clk-mediatek-add-clock-driver-for-mt7987-from-sdk.patch \
  | patch -p1          # supplies mediatek,mt7987-clk.h AND mediatek,mt7987-resets.h
cd target/linux/mediatek/dts
cpp -nostdinc -x assembler-with-cpp -I "$SP/…/include" -I . -undef -D__DTS__ \
    -o "$SP/board.pp" mt7987a-<board>.dts
dtc -I dts -O dtb -o "$SP/board.dtb" "$SP/board.pp"
```

The exact point release from `target/linux/generic/kernel-6.18` need not be in
`dl` — any nearby 6.18 tarball has the same dt-bindings. Compile a *sibling*
board too and diff the warning lists: everything inherited from
`mt7987.dtsi`/`mt7987a.dtsi` (`oscillator@0`, `trng@1020f000`, `usb-phy@11c50000`,
the `memory` stub, `syscon@15000000`) appears for both, so only the board-local
warnings are findings. `dtc -I dtb -O dts` on the result then settles what the
merged tree really contains — e.g. that cpp splices `bootargs` line
continuations and leaves the literal tabs in the string.

See also [[cudy-oem-firmware-dtb]], [[ev-sw-gpio-keys-dead]],
[[pwm-fan-supply-vs-pwm-pin]], [[netdev-name-from-dt-label]] and
[[block-partition-nvmem-legacy-vs-gpt]].
