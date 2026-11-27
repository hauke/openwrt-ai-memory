---
name: kernel-is-enabled-wireless-guard-dead
type: subsystem
description: wireless drivers (ath9k, ath10k, mt76, …) are built from the mac80211 backports package, so the kernel's own CONFIG_ATH9K* etc. are never set; an upstream kernel-side `IS_ENABLED(CONFIG_<wifi driver>)` guard is dead code in OpenWrt, and "upstreamed, drop our patch" is wrong if stable added such a guard
learned: openwrt/openwrt#25331 (6.18.53 bump), 2026-09-27
verified: grep -n 'CONFIG_ATH9K' target/linux/generic/config-6.18; grep -n ATH9K_AHB package/kernel/mac80211/ath.mk
---

`target/linux/generic/config-6.18` has `# CONFIG_ATH9K is not set`, and no target
overrides it. ath9k and the other wireless drivers come from `package/kernel/mac80211`,
which uses backports. Backports turns the driver options on as `CPTCFG_*`, for example
`config-$(CONFIG_TARGET_ath79) += ATH9K_AHB` in `ath.mk`. None of that reaches the
kernel's autoconf. So in *kernel* code (arch/, drivers/gpio/, platform glue) any
`#if IS_ENABLED(CONFIG_ATH9K_AHB)` or similar wireless-driver symbol always compiles
the `#else` branch.

The 6.18.53 case: ath79 carried `341-wifi-ath9k-obtain-system-gpios.patch`, which
registers an `"ath9k"` gpiod lookup table in `gpio-ath79.c` unconditionally. Stable
`70d472076ce4` merged the same change *inside* `#if IS_ENABLED(CONFIG_ATH9K_AHB)` with an
empty stub, so deleting ours as "upstreamed" silently drops the table. Backports-7.2's
`ath9k_hw_gpio_cfg_soc()` needs that table (`gpiod_get_index(NULL, "ath9k", …)`). Without
it the request fails, and every later `ath9k_hw_set_gpio`/`gpio_get` on that pin hits
`WARN_ON(1)`. A reviewer's run test on a WDR4300 showed exactly these stack traces. 6.12
stable did not take the commit (checked up to 6.12.111).

How to apply: when a bump deletes a patch as "upstreamed", diff its payload against the
stable commit (see [[kernel-bump-semantic-overlap-audit]]). Any added
`IS_ENABLED(CONFIG_<something only backports builds>)` means the deletion is not a no-op.
Backports source for reading the consumer side is `/home/hauke/openwrt/dl/backports-<ver>.tar.zst`.

Resolution (verified in the tree at e01f19c298): hauke ruled on the PR thread that the
fix is an extra OpenWrt patch deleting the upstream guard, not a revert or a `#define`.
It landed as `ath79/patches-6.18/341-wifi-ath9k-always-register-system-gpios.patch`,
which removes the `#if`/`#else` stub, and the assembled `gpio-ath79.c` again registers
the table unconditionally. The same shape is the fix for any future guard of this kind.

A related non-issue from the same bump: a `backport-<X.Y>/` patch that carries an
"OpenWrt adaptation" dropping an arm for a symbol only a target-local patch defines
(`946-…mt7530…lpi_interfaces` without `priv->id != ID_EN7528`, re-added by econet `781`)
is correctly deleted once stable picks up *both* upstream commits. Check that
`git grep <symbol> <new-tag> -- <header>` finds it for every target, and that the
new tag's code shows the upstream form.
