---
name: kconfig-hack-promotes-select-only-symbols
type: false-positive
description: OpenWrt's `generic/hack-<X.Y>/251-kconfig.patch` gives 22 otherwise select-only kernel symbols a visible prompt (CRYPTO_ALGAPI/AEAD/SKCIPHER/HASH/RNG, TEXTSEARCH*, NETFILTER_NETLINK, SND_*, PAGE_POOL, CRC4/7/8/16, …), so "upstream dropped the last `select` for X, therefore our `CONFIG_X=y` line is now dead" is not a valid inference for those symbols
learned: openwrt/openwrt#24800, 2026-09-11 (raised by an earlier review round, refuted by @graysky2, re-verified here)
verified: grep -A2 'config CRYPTO_RNG' target/linux/generic/hack-6.18/251-kconfig.patch   # -tristate / +tristate "RNG"
---

A kernel point-release bump that removes a `select` is a tempting finding: "symbol X was
only selected by driver Y, upstream just dropped that select, so the `CONFIG_X=y` line in
`target/linux/<t>/config-<X.Y>` is unselectable now and needs a `kernel_oldconfig`
refresh". **Check `251-kconfig.patch` before writing that.**

The hack exists precisely to make select-only symbols settable from OpenWrt's config, and
it converts `tristate`/`bool` into `tristate "…"`/`bool "…"` for 22 symbols:

- crypto core: `CRYPTO_ALGAPI`, `CRYPTO_AEAD`, `CRYPTO_SKCIPHER`, `CRYPTO_HASH`,
  `CRYPTO_RNG`
- `TEXTSEARCH`, `TEXTSEARCH_KMP/BM/FSM`, `BTREE`
- `NETFILTER_NETLINK`, `NETFILTER_FAMILY_BRIDGE`
- `SND_HWDEP`, `SND_SEQ_DEVICE`, `SND_COMPRESS_OFFLOAD/ACCEL`
- `PAGE_POOL`, `PAGE_POOL_STATS`
- `CRC4`, `CRC7`, `CRC8`, `CRC16`
- plus the `BCMA_*`/`SSB_*` helper symbols

Concrete case: 6.18.49 dropped `select CRYPTO_RNG` from `CRYPTO_DEV_QCOM_RNG`
("crypto: qcom-rng - Remove crypto_rng interface"), and on qualcommax/qualcommbe that
was the only selector in their configs. The conclusion "those two `CONFIG_CRYPTO_RNG=y`
lines are now dead" is still wrong — the prompt keeps the symbol user-settable with no
dependencies, so `kernel_oldconfig` leaves the line alone.

The inference *is* valid when the symbol itself disappears upstream: 6.18.50 deleted
`CRYPTO_DEV_SUN8I_CE_PRNG`/`CRYPTO_DEV_SUN8I_SS_PRNG` from
`drivers/crypto/allwinner/Kconfig`, and Hauke's ruling on that one was to drop the three
now-dead lines from `sunxi`/`d1`. So the test is *does the symbol still exist*, not *is it
still selected*:

```sh
git --git-dir=$LINUX_GIT show v<new>:<path>/Kconfig | grep -c 'config <SYMBOL>$'
grep -rn 'config <SYMBOL>$' -A3 target/linux/generic/hack-<X.Y>/251-kconfig.patch
```

## The mirror image: dropping a patch that *widened* a menu

An OpenWrt patch that relaxes a `menu … depends on` exposes **every** symbol inside that
menu, and the target configs grow lines for all of them. When upstream fixes the same
problem differently and the patch is dropped, those lines must go with it. #24800's
6.18.51 bump is the worked example: `airoha/221-01-*` widened
`menu "MediaTek PM Domains"` to `ARCH_MEDIATEK || ARCH_AIROHA` so
`AIROHA_CPU_PM_DOMAIN` could be reached; upstream `6e96e2bb1065` instead moved that
symbol *out* of the menu (`depends on ARCH_AIROHA || COMPILE_TEST`,
`default ARCH_AIROHA`). Dropping the patch is then right, and the two
`# CONFIG_MTK_SCPSYS… is not set` lines it had exposed in `an7581`/`an7583` become
unreachable and are dropped in the same commit. The check is to read the upstream
Kconfig at the new tag and ask which symbols are still visible for that ARCH, not to
assume the patch and the upstream fix are interchangeable — here they are not, they only
solve the same bug.

See [[kernel-bump-semantic-overlap-audit]] for the `-- '*Kconfig*'` sweep that surfaces
these in the first place.
