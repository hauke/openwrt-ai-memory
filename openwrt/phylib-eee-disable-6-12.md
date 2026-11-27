---
name: phylib-eee-disable-6-12
type: subsystem
description: how a PHY driver durably disables EEE on 6.12 (no phy_disable_eee before 6.12.111): eee_broken_modes is still a u32 of raw MDIO_AN_EEE_ADV bits that masks every write, eee_enabled gates the advertisement, and stable 6.12.111/6.18.53 later pulled in phy_disable_eee + the MT7530 fix
learned: openwrt/openwrt#25206, 2026-09-26
verified: git --git-dir=$LINUX_GIT log --oneline v6.12.110..v6.12.111 -- drivers/net/phy/mediatek/ drivers/net/phy/phy_device.c
---

These facts are for **6.12.108**. The 6.13 conversion of `eee_broken_modes` to a linkmode
(`eee_disabled_modes`) is not in 6.12:

- `u32 eee_broken_modes` holds raw register-7.60 bits. `genphy_c45_write_eee_adv()` does
  `val &= ~phydev->eee_broken_modes` before writing, so `~0U` or `-1` masks every cap1
  mode whatever `advertising_eee` or ethtool asks for. `micrel.c` already uses `-1`.
- `genphy_c45_an_config_eee_aneg()` checks the standalone `phydev->eee_enabled`, not
  `eee_cfg.eee_enabled`. `eee_cfg` only feeds ethtool reporting and `enable_tx_lpi`.
- `phy_probe()` calls the driver's `.probe` *first* and only then reads the advertisement
  back (`eee_enabled = !linkmode_empty(advertising_eee)`) and runs
  `of_set_phy_eee_broken()`. That function returns early when the PHY has no OF node,
  and otherwise overwrites `eee_broken_modes`. So a `.probe` that zeroes 7.60 leaves
  `eee_enabled` false, and any struct state that must survive belongs in
  `config_init`.
- On 6.12.108, `phy_support_eee()` is called only by genet, fec, lan743x, r8169 and
  stmmac. No DSA or mtk_eth path calls it, so nothing turns EEE back on for a switch PHY.

`phy_disable_eee()` (upstream b55498ff14bd, v6.14) came to 6.12 in **6.12.111** as
`11bcf2ab9f20`, a Stable-dep-of the MT7530 EEE fix `ccbe7540e4aa`. The same release also
pulled in the mediatek PHY reorg `eceb15fbc345`, which OpenWrt already carries as
`backport-6.12/720-04`. 6.18 got the fix in **6.18.53** (`63756bdb693b`). Any hand-rolled
OpenWrt copy of that fix must therefore be deleted at the 6.12.111 / 6.18.53 bumps.
The upstream `phy_disable_eee()` zeroes `supported_eee` and `advertising_eee` plus the
two `eee_cfg` flags. It does not touch `eee_enabled` or `eee_broken_modes`: with
`supported_eee` empty, `genphy_c45_write_eee_adv()` skips the register write entirely.

A standalone `mtk-ge.o` builds on the host from the full generic 6.12 series
([[kernel-driver-compile-check-on-host]]). `CONFIG_MEDIATEK_GE_PHY=y` is set in
`ramips/mt7621`, the mediatek subtargets and `rockchip/armv8` `config-6.12`.
