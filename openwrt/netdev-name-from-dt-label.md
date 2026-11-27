---
name: netdev-name-from-dt-label
type: subsystem
description: `label` (and `openwrt,netdev-name`) on an ethernet-controller/DSA-port node renames the netdev from OpenWrt userspace preinit, not from the kernel — so `label = "lan1"` on a `&gmacN` really does produce a `lan1` interface
learned: openwrt/openwrt#24679, 2026-08-22
verified: cat target/linux/mediatek/filogic/base-files/lib/preinit/04_set_netdev_label
---

`label = "lan1";` on a `&gmac0`-style `ethernet-controller` node is **not** dead,
even though nothing in the kernel reads it. The rename happens in userspace:

```sh
# target/linux/<target>/[<subtarget>/]base-files/lib/preinit/04_set_netdev_label
for dir in /sys/class/net/*; do
	[ -r "$dir/of_node/label" ] || continue
	read -r label < "$dir/of_node/label"
	[ "${dir##*/}" = "$label" ] && continue
	ip link set "${dir##*/}" name "$label"
done
# ...then the same loop again for of_node/openwrt,netdev-name
```

It works because the MAC driver attaches the DT node to the netdev
(`eth->netdev[id]->dev.of_node = np` in `mtk_add_mac()`), which is what exposes
`/sys/class/net/ethN/of_node`.

Targets shipping the script (checked at 2026-08-22): `mediatek/filogic`,
`airoha`, `ramips/mt7621`, `microchipsw/lan969x`, `qualcommax/ipq50xx`. On any
other target the property is genuinely inert — `qualcommbe` needed
`0339-net-ethernet-qualcomm-Add-support-for-label-property.patch` to do it in the
driver instead.

Consequences worth checking in a review:

- **Don't report `label` on a `&gmacN` as a no-op** without grepping for
  `04_set_netdev_label` in that target's base-files. Confirmed empty:
  `git --git-dir=<linux.git> grep '"label"' v6.18 -- drivers/net/ethernet/mediatek/`
  and `net/core/`.
- `openwrt,netdev-name` is the second, preferred spelling and runs in a separate
  pass *after* all `label` renames, so the two cannot collide with each other.
- Renames are sequential over the glob-sorted `/sys/class/net/*`, so a target
  name that is still occupied when its turn comes makes `ip link set` fail
  silently — worth a look when a board maps e.g. `eth1 → lan0` and `eth0 → lan1`.
- `label` on a DSA `port@N` is a different, kernel-side mechanism; this note is
  only about MAC/netdev nodes.

See also [[mt7987-target-conventions]].
