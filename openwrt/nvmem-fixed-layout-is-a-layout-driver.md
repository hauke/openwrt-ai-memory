---
name: nvmem-fixed-layout-is-a-layout-driver
type: subsystem
description: From 6.12.104 / 6.18.45 `fixed-layout` nvmem cells come from a layout-bus driver instead of synchronously inside `nvmem_register()`; OpenWrt's `mac-base` hook still fires, but consumers now get `-EPROBE_DEFER` first, so a MAC-from-flash driver that ignores it falls back to a random MAC
learned: openwrt/openwrt#24808, 2026-08-22; 6.18 side audited on #24800, 2026-08-23; consumer audit re-run and extended on #24924, 2026-08-27
verified: git --git-dir=$HARNESS/linux.git show v6.12.104:drivers/nvmem/layouts/fixed-layout.c
---

Mainline `b5be879519291f139fa7b365fd0dbc84710e4919` ("nvmem: layouts: Add
fixed-layout driver", v7.2) was picked into stable as `751cc1534316` in **6.12.104**
and `9dbe1d011189` in **6.18.45**. It:

- un-`static`s `nvmem_add_cells_from_dt()` and `EXPORT_SYMBOL_GPL`s it, declaring it
  in `drivers/nvmem/internals.h` and adding a `static inline … -EOPNOTSUPP` stub to
  `include/linux/nvmem-provider.h` for `CONFIG_NVMEM=n`;
- deletes `nvmem_add_cells_from_fixed_layout()` **and its call site in
  `nvmem_register()`**;
- deletes the `of_nvmem_layout_skip_table` entry in `layouts.c` that used to keep
  `fixed-layout` off the nvmem-layout bus;
- adds `drivers/nvmem/layouts/fixed-layout.c` as `obj-$(CONFIG_NVMEM_LAYOUTS)`.

Two consequences for OpenWrt, both checked rather than assumed:

**The `mac-base` hook still runs.** `pending-<X.Y>/804-*` and `809-01-*` gate on
`of_device_is_compatible(np, "fixed-layout")` inside `nvmem_add_cells_from_dt()`.
`fixed_layout_add_cells()` passes the layout *container* node
(`of_nvmem_layout_get_container()`), whose compatible is `fixed-layout`, so the gate
still matches and `nvmem_layout_parse_mac_base()` is still reached. The only edit the
two patches need is context/line numbers — verified by replaying them at v6.12.104.

**It is now config-gated — but not in practice.** Before, fixed-layout cells were
parsed by core unconditionally; now they need the layout bus, i.e.
`CONFIG_NVMEM_LAYOUTS`. That symbol is a **promptless** `bool` (`depends on OF`)
`imply`d by `NVMEM`, so with an invisible symbol the implied lower limit simply
wins: it is `y` wherever `NVMEM && OF`, and the explicit `CONFIG_NVMEM_LAYOUTS=y`
lines in target configs are recorded state, not the thing that turns it on.
Nothing in `target/linux/` sets `# CONFIG_NVMEM_LAYOUTS is not set`, which is the
only way it could come out `n`:

```sh
grep -rn 'CONFIG_NVMEM_LAYOUTS is not set' target/linux/    # must be empty
```

Do *not* flag a config-`<X.Y>` that has `CONFIG_NVMEM=y` and no
`CONFIG_NVMEM_LAYOUTS=y` line — `target/linux/armsr/armv8/config-6.18` is exactly
that and is fine. On 6.12 all 23 NVMEM targets happen to carry the line explicitly.

**The consumer side is where it bites: a new `-EPROBE_DEFER` window.** Before, the
`of_nvmem_layout_skip_table` entry meant `nvmem->layout` stayed `NULL` for
fixed-layout and the cells were added synchronously inside `nvmem_register()`. Now
`nvmem_layout_create_device()` sets `nvmem->layout` during `nvmem_register()`
(`layouts.c:185`) while the cells wait for the driver to bind, and
`nvmem_layout_module_get_optional()` (`core.c:1403`) makes `of_nvmem_cell_get()`
return `-EPROBE_DEFER` until then. The window is **link order, not a race**:
`nvmem_init()` is a `subsys_initcall`, but the driver is
`module_nvmem_layout_driver()` → `device_initcall`, and `drivers/Makefile` puts
`nvmem/` at line 181, after `mtd/` (87) and `net/` (92). So flash registers its
nvmem device, the ethernet driver probes and defers, and only later does the
layout driver bind and trigger the re-probe.

**So "the same code was run-tested on another series" is not sufficient evidence.**
It only exercises consumers that propagate `-EPROBE_DEFER` — `mtk_eth_soc.c:4839`
does, which is why the filogic test on #24800 passed. The check to run on a bump
that pulls this in is: for every target whose DTS uses `fixed-layout` for a MAC,
does the consuming driver guard on `-EPROBE_DEFER`?

```sh
grep -rn -A6 'of_get_mac_address\|of_get_ethdev_address' <driver>   # want: if (err == -EPROBE_DEFER) return err;
```

Measured on 6.12 (openwrt/openwrt#24808): lantiq (`lantiq_xrx200.c`,
`lantiq_etop.c` — both via OpenWrt patches), ipq806x (`stmmac_platform.c`),
siflower (`sfxgmac.c`), bcm53xx (`bgmac-*.c`) and bmips' `ssb/fallback-sprom.c`
all guard; **bmips' `bcm6368-enetsw.c` and `bcm6348-enet.c`** (OpenWrt-only files
under `target/linux/bmips/files/`) discard the return value and fall back to
`eth_hw_addr_random()`, and 28 bmips boards take their MAC from a `fixed-layout`
node with no `base-files` fallback. OpenWrt has fixed this exact pattern before —
`50e7e5c80d` "lantiq: xrx200: handle EPROBE_DEFER for MAC address", for the
u-boot-env layout; 6.12.104 just moves `fixed-layout` into the same category.

**Both bmips drivers were fixed in #24808** (commit "bmips: enet: handle
EPROBE_DEFER for the MAC address", carried in the same series as the 6.12.104
bump). Re-run the grep above to confirm the guard is still there, **and check
where it sits**. CORRECTED (#25454, 2026-10-05): in `bcm6368-enetsw.c` that commit
(`ed545519eeff`, 25.12: `93ddab6e2b`) put the guard *after* the
`genpd_dev_pm_attach_by_id()` loop. On the >1-power-domain SoCs (bcm6318/6328/6362,
all 12 in-tree boards there use a fixed-layout MAC) every retry then fails with
`-EEXIST` → `-EINVAL`, i.e. no ethernet at all instead of a random MAC. See
[[probe-defer-after-genpd-attach-by-id]]. `bcm6348-enet.c` has nothing non-devm
before its guard and is fine. Two durable bits from that fix: `ret` is already declared in both probe
functions and every later read of it is reassigned first, so the guard can reuse
it; and `bcm6348-enet.c` is compiled **only** where `CONFIG_BCM6348_ENET=y`, i.e.
bmips/**bcm6358** alone. CI skips bcm6358 when a PR also touches files outside
`target/linux/bmips/` (then it builds only bmips/bcm6318). A bmips-only diff builds
all six subtargets, bcm6358 included (#25454's run 36384547978).

Scale: `fixed-layout` appears in 1227 in-tree `.dts*` files and `mac-base` in 529;
on the 6.12 targets it is bmips, lantiq, ipq806x, siflower and one bcm53xx board.
The legacy `compatible = "nvmem-cells"` partition form is **not** affected — it goes
through `add_legacy_fixed_of_cells` with `nvmem->layout == NULL`.

## The 6.18 side of the same audit (openwrt/openwrt#24800)

Run the same check per kernel series, because the target sets do not overlap: on
6.18 the 6.12 casualties are irrelevant — bmips, lantiq, bcm53xx, bcm27xx, bcm47xx
and uml are all still `KERNEL_PATCHVER:=6.12`, and 32 other targets are on 6.18.

Guarding correctly on 6.18 (checked at v6.18.46, re-checked at v6.18.44): `ag71xx` (ath79),
`mtk_eth_soc` (ramips, mediatek), `airoha_eth`, `stmmac_platform`
(rockchip/stm32/sunxi/starfive/d1/qualcommax-ipq5018), `mvpp2_main`, `gianfar`
(mpc85xx), `ibm/emac` (apm821xx), plus the OpenWrt-only `ipqess` (ipq40xx),
`qca_edma` (qualcommax) and `rtl838x_eth` (realtek), and the generic
`bcma`/`ssb` `fallback-sprom.c`. **Four** do not:

- `drivers/staging/octeon/ethernet.c:412` — `if (ret) eth_hw_addr_random(dev);`.
  `cn7130_ubnt_edgerouter-e300.dtsi` hangs three `&pip/interface@0/ethernet@N` MACs
  off a `mac-base` cell in a `fixed-layout` node on an **MTD** partition, and
  `octeon/base-files/etc/board.d/01_network` only names interfaces. Random MAC per
  boot. `CONFIG_OCTEON_ETHERNET=y`.
- `drivers/net/ethernet/marvell/mvneta.c:5630` — falls back to
  `mvneta_get_mac_addr()` (the hardware register) and then `eth_hw_addr_random()`.
  `CONFIG_MVNETA=y`; the boards are `armada-385-fortinet-fg-xxe.dtsi`,
  `armada-380-iij-sa-w2.dts`, `armada-385-nas1dual.dts`, all cortexa9, which has no
  `base-files/etc/board.d`.
- `net/dsa/dsa.c:512` — `of_get_mac_address(dp->dn, dp->mac);`, result discarded, so
  a deferred user port keeps `dp->mac` zero and `dsa_user_create()` inherits the
  conduit MAC. Upstream code, not OpenWrt's, and it hits every target with an
  `nvmem` `mac-address` on a DSA user port (ipq40xx alone has 26 boards). It affects
  6.12.104 identically, so it is an upstream fix, not a bump blocker.
  **FIXED in-tree since `679b73b188` ("kernel: dsa: handle EPROBE_DEFER when
  reading port MAC addresses", Hauke): `704-net-dsa-support-EPROBE_DEFER-when-reading-the-port-M.patch`
  exists in *both* `pending-6.12/` and `pending-6.18/` and propagates the
  deferral from `dsa_port_setup()` and `dsa_tree_setup_ports()`. Do not re-raise
  a `nvmem-cells = <&mac_wan>` on a `switch0 port@N` as broken — re-run
  `ls target/linux/generic/pending-*/704-net-dsa-*` to confirm the patch is still
  there. (Checked 2026-09-06 on #22141.)**

**The control that separates a regression from a pre-existing break is the
provider's own link position.** `drivers/Makefile`: `mtd/` 87, `spi/` 88, `net/` 92,
`i2c/` **116**, `nvmem/` 182. A cell on an MTD partition existed before the ethernet
driver probed and stops existing at .45 → regression. A cell on an I²C EEPROM never
existed that early → already deferring today, not this bump's doing. That is exactly
the difference between octeon's two boards: `cn7130_ubnt_edgerouter-e300` (MTD,
regression) and `cn6130_cisco_vedge1000` (`atmel,24c512`, pre-existing).

Modules are safe: anything kmodloader loads (mt76, for one) runs long after the
layout driver has bound, which is why wifi MACs from `fixed-layout` are not exposed.

## Added on #24924 (2026-08-27)

**A fourth unguarded 6.18 consumer the first audit missed:
`drivers/net/ethernet/cavium/octeon/octeon_mgmt.c:1501`** —
`result = of_get_ethdev_address(...); if (result) eth_hw_addr_random(netdev);`.
It binds `compatible = "cavium,octeon-5750-mix"`, which in-tree is only
`cn6130_cisco_vedge1000.dts`'s `mgmt0`, and OpenWrt carries no patch for it.
`CONFIG_OCTEON_MGMT_ETHERNET=y`, `module_platform_driver()` (so a guard would
work), and octeon's `board.d/01_network` makes `mgmt0` that board's **LAN**
interface. Its cell is on the I²C `atmel,24c512`, so it is a pre-existing break,
not a .45 regression — but the pip-side fix in #24924 does not reach it. The
lesson for the sweep: grep the *whole* `drivers/net/ethernet/<vendor>/` dir, not
just the one driver a target's DTS obviously uses — a board can have two
ethernet drivers.

**Always compare the landing point against what `main` actually pins.** The two
series are out of step and the intuition ("6.18 is newer, so it broke there
first") is backwards:

    cat target/linux/generic/kernel-6.18 target/linux/generic/kernel-6.12

Still `.44` on **2026-09-06** (`LINUX_VERSION-6.18 = .44`), so the 6.18 side of
this has *not* gone live yet — a 6.18 board taking a MAC from a `fixed-layout`
cell is fine on `main` today for two independent reasons.

On 2026-08-27 that was `.44` and `.105`: the regression was live on **6.12**
(≥ .104) and **not yet** on 6.18 (`v6.18.44` still has the
`of_nvmem_layout_skip_table` entry and no `drivers/nvmem/layouts/fixed-layout.c`;
it arrives in v6.18.45). So a fix landing only in `*-6.18/` can be correct for a
6.18-only target (mvebu, octeon) and still miss every board that is broken today.

**`net/dsa/dsa.c` needs no adaptation between the series.** Both hunks
(`dsa_port_setup()` `case DSA_PORT_TYPE_USER`, and `dsa_tree_setup_ports()`) are
byte-identical in v6.18.44 and v6.12.105 — a `pending-6.18` patch applies to
6.12 with `patch -F0`, zero fuzz, zero offset. Verified by extracting the file
out of `linux.git` into a bare `net/dsa/` and dry-running the patch.

**The 6.12 DSA casualties are lantiq.** Six DTS files put an `nvmem`
`mac-address` on a `gswip_ports/port@N`; the conduit is `&eth0` (`port@6 {
ethernet = <&eth0>; }` in `vr9.dtsi`), *not* `&ppe`, so the comparison that
decides whether the bug is visible is user-port cell vs `&eth0` cell:

- `vr9_arcadyan_vgv7519.dtsi` (index 0 vs 1) and
  `vr9_arcadyan_vgv7510kw22.dtsi` (2 vs 0) — `fixed-layout` on a plain
  `lantiq,nor`, i.e. **newly regressed by 6.12.104**;
- `vr9_bt_homehub-v5a.dts` (4 vs 0, `fixed-layout` inside a UBI volume) and
  `vr9_zyxel_p-2812hnu-fx.dtsi` / `vr9_lantiq_easy80920.dtsi` (1 vs 0,
  `compatible = "u-boot,env"`) — already deferring before .104;
- `vr9_arcadyan_vrv9510kwac23.dts` — same cell index as the conduit, so the bug
  is invisible there.

A one-shot finder for "user port with an nvmem MAC", which beats grepping
because the enclosing node name is what matters: track `{`/`}` depth per line
and print the node path whenever `nvmem-cell-names` mentions `mac-address`,
then filter the path for `port@`. See [[dts-compile-headers-only]] for the
heavier alternative.

**Before endorsing an `-EPROBE_DEFER` propagation fix, check the layout driver is
built-in on the affected target.** Propagating the deferral is only safe if the
provider binds in-kernel; if the layout driver were `=m`, the consumer would bind
only after kmodloader runs in userspace — i.e. after `board.d` network config —
turning a MAC fix into a boot regression. On lantiq/6.12, the target that carries
every DSA casualty above, all three provider classes are `=y`
(`CONFIG_NVMEM_LAYOUTS=y` and `CONFIG_NVMEM_LAYOUT_U_BOOT_ENV=y` in
`config-6.12`, `CONFIG_MTD_UBI_NVMEM=y` in `xrx200/config-6.12`), so the check
passes there — but it is per-target, and `NVMEM_LAYOUT_U_BOOT_ENV` /
`NVMEM_LAYOUT_SL28_VPD` / `NVMEM_LAYOUT_ONIE_TLV` are all `tristate`. Only
`fixed-layout.o` is unconditional: it is `obj-$(CONFIG_NVMEM_LAYOUTS)` with no
symbol of its own, and `NVMEM_LAYOUTS` is the promptless `bool` described above.

    grep -n 'NVMEM_LAYOUT' target/linux/<t>/config-<X.Y> target/linux/<t>/*/config-<X.Y>


## Added on #25055 (2026-09-11) — the audit is per *branch*, not per kernel series

`openwrt-25.12` has **all 45 targets on `KERNEL_PATCHVER:=6.12`** (see
[[release-branch-all-targets-one-kernel]]), so backporting the .104 bump there exposes the
whole 6.18 casualty list on 6.12 at once, and main's own 6.12 audit (13 targets) covers
none of it. Re-run the audit against the branch, not against `main`.

Result of that re-run, reading each driver out of the *assembled* tree (generic + target
patches + `files*` overlays): ath79 `ag71xx_main.c`, mediatek/ramips-mt7621 `mtk_eth_soc.c`,
ipq40xx `ipqess.c`, qualcommax/ipq806x `stmmac_platform.c`, mpc85xx `gianfar.c`, realtek
`rtl838x_eth.c`, airoha `airoha_eth.c`, mvebu `mvneta.c`/`mvpp2_main.c` and lantiq (both
patches already on 25.12) all guard. **One does not:**

**ramips' legacy `target/linux/ramips/files/drivers/net/ethernet/ralink/mtk_eth_soc.c`.**
`fe_init()` (which is `.ndo_init`, so the octeon shape) does the bare
`if (of_get_ethdev_address(...)) eth_hw_addr_random(dev);`. It is built on **five of six**
ramips subtargets — `CONFIG_NET_RALINK_SOC=y` in mt7620/mt76x8/rt288x/rt305x/rt3883;
`CONFIG_NET_MEDIATEK_SOC=y` is **mt7621 only** — and **255 board DTS** hang `&ethernet`'s
`mac-address` off a `fixed-layout` cell on an SPI-NOR partition (mt7620 74, mt76x8 83,
rt305x 84, rt288x 7, rt3883 7). `main` fixed it in **`0780972fd5c5`** ("ramips: mtk_eth_soc:
handle EPROBE_DEFER for MAC", 2026-02-07) by moving the read into `fe_probe()`; the 25.12
branch point is `c25265953b9c` (2025-11-23), so the release branch never got it and
`git apply --check` says it still applies cleanly there.

Two refutations from the same sweep, so they are not re-raised:

- mvebu's `701-mvpp2-read-mac-address-from-nvmem.patch` adds an *unguarded*
  `of_get_mac_address()`, but it sits after upstream's
  `of_get_mac_address_nvmem(); if (ret == -EPROBE_DEFER) return ret;` — unreachable while
  deferring.
- apm821xx `ibm/emac/core.c` looks unguarded to a grep for `EPROBE_DEFER`, but it does
  `return dev_err_probe(&dev->ofdev->dev, err, …)`, which propagates. Any guard heuristic
  must treat `dev_err_probe` as a pass.

A one-shot counter for "board takes its ethernet MAC from a fixed-layout cell": match
`&ethernet\s*\{(.*?)\n\};` per `.dts`, collect the `&label` references when the block
mentions `mac-address`, and intersect with the labels defined inside a
`compatible = "fixed-layout"` node across the file's whole `#include` closure. Track brace
depth for the second half and keep a recorded depth while `d <= depth` — filtering on
`d < depth` drops the node on the `compatible` line itself and silently yields zero hits.
