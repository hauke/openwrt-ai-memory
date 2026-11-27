---
name: mt7621-board-dts-facts
type: subsystem
description: MT7621 board-DTS reference — the pin-group→pin map that decides whether a GPIO is reachable, why freeing rgmii2 needs an `&ethernet` pinctrl override, how `serial2 = &uartlite3` really produces ttyS2, and the ramips image/board.d defaults a recipe is compared against
learned: openwrt/openwrt#22141, 2026-09-06
verified: linux.git v6.18.9:drivers/pinctrl/mediatek/pinctrl-mt7621.c; target/linux/ramips/dts/mt7621.dtsi:522; drivers/tty/serial/serial_port.c __uart_read_properties; include/image.mk:551
---

Everything here is a one-command check that a ramips/mt7621 board review keeps
needing. `KERNEL_PATCHVER:=6.18` for ramips on `main`.

## Pin groups → pins (`pinctrl-mt7621.c`, `FUNC(name, mode, first, count)`)

| group | pins | non-gpio functions |
|---|---|---|
| `uart1` | 0–1 | uart1 |
| `i2c` | 3–4 | i2c |
| `uart3` | 5–8 | uart3, **i2s**, spdif3 |
| `uart2` | 9–12 | uart2, pcm, spdif2 |
| `jtag` | 13–17 | jtag |
| `wdt` | 18 | wdt rst, wdt refclk |
| `pcie` | 19 | pcie rst, pcie refclk |
| `mdio` | 20–21 | mdio |
| `rgmii2` | **22–33** | rgmii2 |
| `spi` | 34–40 | spi, nand1 |
| `sdhci` | 41–48 | sdhci, nand2 |
| `rgmii1` | 49–60 | rgmii1 |

So a board that wants GPIOs in the 22–33 range (the usual place for reset
buttons, LEDs, modem-reset lines) must put `"rgmii2"` in a
`&state_default { gpio { … function = "gpio"; } }` block — 32 mt7621 DTS do.
`"jtag"` is in 145 of them and `"wdt"` is near-universal; neither is worth a
comment. `&i2s` and `&uartlite3` are mutually exclusive (both are `uart3_grp`).

**Freeing `rgmii2` also requires overriding `&ethernet`.**
[`mt7621.dtsi:522`](target/linux/ramips/dts/mt7621.dtsi#L522) defaults to
`pinctrl-0 = <&mdio_pins>, <&rgmii1_pins>, <&rgmii2_pins>`, so a board with a
single RGMII port writes `&ethernet { pinctrl-0 = <&mdio_pins>, <&rgmii1_pins>; };`.
A `&state_default` gpio block *without* that override is the bug to look for.

## `serialN` aliases really do renumber the ttys

`mt7621.dtsi:14` already defines `serial0 = &uartlite`; a board `aliases` node
**merges** with it (verified in the decompiled tree). `__uart_read_properties()`
in `drivers/tty/serial/serial_port.c` does
`port->line = of_alias_get_id(dev_of_node(dev), "serial")`, and
`serial8250_find_match_or_unused()` ("try line number first if still available")
honours it — `8250_of.c` itself never mentions aliases, which is the misleading
part. So with `uartlite2` disabled, `uartlite3` is `ttyS1` *unless* the board adds
`serial2 = &uartlite3`. Only one ramips board does; check the alias before
believing a commit message's `/dev/ttySN`.

## Image/board.d defaults a recipe is compared against

- `Device/Default` in `target/linux/ramips/image/Makefile`: `BLOCKSIZE := 64k`,
  `DEVICE_DTS = $$(SOC)_$(1)` (so device `securifi_almond-3s` → DTS
  `mt7621_securifi_almond-3s.dts`), and
  `IMAGE/sysupgrade.bin := append-kernel | append-rootfs | pad-rootfs | check-size | append-metadata`
  — **no `pad-to`**. Adding `pad-to $$$$(BLOCKSIZE)` is a supported deviation (9
  ramips recipes do it); `pad-to 64k` spelled literally is not used elsewhere.
- `include/image.mk:551` — `SUPPORTED_DEVICES := $(subst _,$(comma),$(1))`, so
  the DTS `compatible` must be the device name with `_`→`,`; no explicit
  `SUPPORTED_DEVICES` line is needed for a new board.
- `mt7621/base-files/etc/board.d/02_network` has **two** functions
  (`ramips_setup_interfaces()` lines 5–213, `ramips_setup_macs()` 215–329) — count
  lines before claiming which `case` an arm landed in. Its single-device arms are
  alphabetically sorted (trailing `ruijie,*` is a pre-existing exception), so an
  ordering nit there is real, unlike in `filogic.mk`. A raw
  `uci add_list firewall.@zone[1].network='<wwan>'` inside an arm is established
  precedent (`bolt,arion`, `tozed,zlt-s12-pro`).

## Compiling a board DTS

The [[dts-compile-headers-only]] recipe works unmodified: `mt7621.dtsi` bottoms
out in `dt-bindings` only. ~20 s for both revisions. The
`interrupt-map: Missing property '#address-cells' in node
/interrupt-controller@1fbc0000` warnings (6 of them) are pre-existing
`mt7621.dtsi` noise present on `upstream/main` too — never report them as new.
Compiling both sides and `cmp`-ing the `.dtb` is how a "this refactor into a
shared `.dtsi` changes nothing" claim gets settled in one command.

See also [[mt7621-dtsi-stable-across-kernel-gap]], [[ev-sw-gpio-keys-dead]],
[[netdev-name-from-dt-label]], [[gpio-export-output-is-raw]].
