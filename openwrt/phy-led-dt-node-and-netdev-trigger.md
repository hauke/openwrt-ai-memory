---
name: phy-led-dt-node-and-netdev-trigger
type: subsystem
description: A `leds` node under an `ethernet-phy@N` gives the sysfs name `<mdio-bus-id>:NN:<color>:<function>`; adding LED ops to a PHY driver can only affect boards that already declare such a node, and in board.d the generic `link` mode is safe where `link_<speed>` may silently vanish
learned: openwrt/openwrt#24913, 2026-08-29
verified: git --git-dir=$HARNESS/linux.git show v6.18.44:drivers/net/phy/phy_device.c | sed -n '/static int of_phy_led(/,/^}/p'
---

Everything a PHY-LED review needs, settled against `v6.18.44` (the 6.12 plumbing
is the same — `phy_device.c` already sets `hw_control_is_supported` and
`devname_mandatory` at `v6.12.103`).

**The sysfs name.** Three links in the chain, all checkable:

1. `mtk_mdio_init()` sets the bus id with `snprintf(…, "%pOFn", mii_np)`, i.e.
   the **MDIO node name**. On filogic that node is `mdio-bus`
   (`mediatek/patches-6.18/117-complete-mt7981b-dtsi.patch`), so
   `dev_name(&phydev->mdio.dev)` is `mdio-bus:06` for `reg = <6>`.
2. `of_phy_led()` sets `init_data.devicename = dev_name(&phydev->mdio.dev)` and
   `devname_mandatory = true`.
3. `led_compose_name()` then emits `<devicename>:<color>:<function>`.

Net: `mdio-bus:06:white:wan`. Contrast [[led-label-to-function-conversion]],
where `leds-gpio` leaves `devicename` unset and the name is bare
`<color>:<function>`. `mdio-bus:NN:` names are already in board.d for lantiq
xrx200_legacy and ~10 filogic boards, so the form is well established.

**Scope of a driver-side change.** `of_phy_leds()` returns 0 immediately when the
PHY node has **no `leds` child**, and logs "ignoring leds node defined with no
PHY driver support" when the driver has none of `led_brightness_set` /
`led_blink_set` / `led_hw_control_set`. So adding LED ops to a PHY driver can
only change behaviour on boards that *already* declare a `leds` node under that
PHY — which is enumerable. A brace-matching scan over
`target/linux/**/*.dts*` for a `leds {` inside an `ethernet-phy@N { … }` block
returns ~11 boards tree-wide; on mediatek they are GPY211 / AQR113C / PEF7071
(the PHY is usually named only in the *commit message*, not the DTS, so
`git log -S` on the file is how you identify it). As of 2026-08-29 **no in-tree
DTS binds a `leds` node to an RTL822x**, and none declares an
`ethernet-phy-id001c.c8xx` compatible.

Registration itself writes no hardware: `led_classdev_register_ext()` only calls
`led_update_brightness()`, which is a no-op unless the driver supplies
`led_brightness_get`. The registers are first touched when a trigger is applied.

**`link` vs `link_10 link_100 link_1000 link_2500` in `board.d`.** Not
interchangeable. In `drivers/leds/trigger/ledtrig-netdev.c` the per-speed
attributes live in their own attribute group whose
`.is_visible = netdev_trig_link_speed_visible` filters on the netdev's
`supported_link_modes` (populated by `get_device_state()` and re-evaluated via
`sysfs_update_group()` when `device_name` is written); `link` sits in the
unconditional group. `/etc/init.d/led` writes each mode with
`[ -e /sys/class/leds/$sysfs/$m ] && echo 1 > …` — **missing attributes are
skipped silently**. So at START=96, before the PHY has settled, a per-speed list
can be partly or wholly dropped and the LED ends up programmed for the wrong
speeds. `link` always exists and offload drivers map it to every speed bit.

**RTL8221B specifics** (Linux v7.2 `d3aae4d954f9`, backported in #24913):
`RTL822X_VND2_LED(x) = 0xd032 + 2x`, so `reg = <1>` is `0xd034`; link bits are
10/100/1000/2500 = BIT(0)/(1)/(2)/(5) (`link` → `0x27`), activity is
`BIT(index)` in `0xd040`, polarity `BIT(index)` in `0xd044`. The ops attach to
the `rtl8221b_vb_cg_match_phy_device` / `…vm_cg…` entries;
`RTL_8221B_VB_CG == 0x001cc849`. There is no `led_polarity_set`, so an
`active-low`/`active-high` property on such a node makes `of_phy_led()` return
`-EINVAL`.
