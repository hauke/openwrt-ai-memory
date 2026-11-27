---
name: sunxi-pinctrl-per-subtarget
type: subsystem
description: since 920fa6f06103 every sunxi pinctrl driver is `not set` target-wide and enabled per subtarget; cortexa53's H5 boards need the *H3* R-PIO driver (`PINCTRL_SUN8I_H3_R`), which that commit forgot (fixed on main by aa773443ce6d) — the per-SoC compatible→symbol map, the consumers, and the kconfig.pl merge that shows the effective value
learned: openwrt/openwrt#25588, 2026-10-05; 25.12 side and 6.12 audit from #25625, 2026-10-06
verified: ./scripts/kconfig.pl '+' target/linux/generic/config-6.18 '+' target/linux/sunxi/config-6.18 target/linux/sunxi/cortexa53/config-6.18 | grep PINCTRL_SUN   (on openwrt-25.12: the same with config-6.12)
---

`920fa6f06103` (authored 2025-08-26, committed 2025-10-20, on `openwrt-25.12` too, not on 24.10) turned every
`CONFIG_PINCTRL_SUN*` and `PINCTRL_AXP209` into `# … is not set` in
`target/linux/sunxi/config-<X.Y>` and re-enabled them in the subtarget configs. An explicit
`not set` in the target config beats the upstream Kconfig `default` (H3_R defaults to
`MACH_SUN8I || (ARM64 && ARCH_SUNXI)`), so a symbol a subtarget does not list is simply off.

The cortexa53 SoC → driver map (v6.18.54 DTS, identical on v6.12.108):

    A64   pio sun50i-a64-pinctrl   r_pio sun50i-a64-r-pinctrl   → SUN50I_A64{,_R}
    H5    pio sun50i-h5-pinctrl    r_pio sun8i-h3-r-pinctrl     → SUN50I_H5 + SUN8I_H3_R
    H6    pio sun50i-h6-pinctrl    r_pio sun50i-h6-r-pinctrl    → SUN50I_H6{,_R}
    H616  pio sun50i-h616-pinctrl  r_pio sun50i-h616-r-pinctrl  → SUN50I_H616{,_R}

H5's `r_pio` comes from `arm/allwinner/sunxi-h3-h5.dtsi`, which is the trap. 920fa6f06103
left cortexa53 without `SUN8I_H3_R` on both main and 25.12. `main` fixed it with
`aa773443ce6d` (2026-10-04, `cortexa53/config-6.18`). #25588 shows CLOSED with no merge
commit, because the change was pushed directly. The 25.12 counterpart goes into
`cortexa53/config-6.12`. Grep that file before assuming it landed. Every 25.12 release from
v25.12.0 through v25.12.5 shipped without the driver. All six H5 boards in
`image/cortexa53.mk` reference `&r_pio` on both 6.12.108 and 6.18. The consumers are LEDs,
keys, wifi pwrseq, the `vdd-cpux` gpio-regulator (neo-plus2, r1s-h5) and `usb0-vbus` (PL2).
libretech-all-h3-cc-h5 has six references, all inherited from
`arm/allwinner/sunxi-libretech-all-h3-cc.dtsi`, so a grep of the board `.dts` alone shows zero.
The `usb0-vbus` one makes `phy-sun4i-usb` defer, which takes every EHCI/OHCI down with it,
including the R1S H5's LAN `eth1` (RTL8153 on `ehci1`).

`PINCTRL_AXP209` (`x-powers,axp813-gpio` in `axp803.dtsi`) is off for cortexa53. That is
harmless there, because no cortexa53 board DTS references `axp_gpio`. All 14 cortexa53
profiles were checked on 6.12.108, OpenWrt's `patches-6.12` included. With `SUN8I_H3_R`
added, every `pio`/`r_pio` compatible on that subtarget has its driver, so the H3_R line
is the only fix 920fa6f06103 needs there.

When a sunxi config refresh or a new board lands, check the board's `pio`/`r_pio`
compatibles against the subtarget's `=y` list. A missing R-PIO driver does not show up as
a build failure, only as deferred probes at runtime. SUNXI_DTS names come from the profile
name unless the recipe overrides `SUNXI_DTS` (libretech, olimex), so read the recipe
rather than deriving the `.dts` name.

See also [[kernel-config-file-symbol-order]].
