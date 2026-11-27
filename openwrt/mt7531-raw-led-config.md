---
name: mt7531-raw-led-config
type: subsystem
description: MT7531 raw mediatek,led-config is consumed by generic hack 766 during config_init; explicit switch mdio child nodes associate those properties with PHYs
learned: openwrt/openwrt#26234, 2026-10-31
verified: cat target/linux/generic/hack-6.18/766-net-phy-mediatek-ge-add-LED-configuration-interface.patch; git --git-dir=/home/hauke/openwrt/openwrt-harness/harness/linux.git show v6.18.55:drivers/net/dsa/mt7530.c
---

On the reviewed 6.18 tree, generic hack 766 reads `mediatek,led-config`
from the PHY's OF node in MT7531 `config_init`, interpreting alternating
32-bit cells as register/value pairs and writing them to MDIO_MMD_VEND2.
This is a raw hardware configuration interface, separate from PHY LED
child nodes and Linux LED triggers.

Linux 6.18.55 `mt7530_setup_mdio()` looks up the switch's `mdio` child
and registers it with `devm_of_mdiobus_register()`. Explicit PHY children
and port `phy-handle` references therefore connect per-PHY OF properties
to the driver. Existing examples include ASUS TUF AX6000 and Ruijie RG-X60 Pro.

The JioRouter JIDU6J01 DTS is also used by the image recipe's JIDU6201,
JIDU6401, JIDU6601 and JIDU6701 aliases. Board-specific LED writes in that
DTS affect all five advertised variants.
