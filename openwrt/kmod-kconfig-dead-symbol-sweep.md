---
name: kmod-kconfig-dead-symbol-sweep
type: tooling
description: a `KCONFIG` entry in `package/kernel/linux/modules/*.mk` for a symbol no kernel series on the branch defines is a pure no-op, so a removal PR is settled by an existence check alone; `out/openwrt/kmod-kconfig-symbol-sweep.sh` does it per file in ~0.6 s (all 16 files ~19 s), and on main 2026-10-15 it still finds 80 such symbols after #20592
learned: openwrt/openwrt#20592, 2026-10-15
verified: out/openwrt/kmod-kconfig-symbol-sweep.sh . <linux.git> package/kernel/linux/modules/crypto.mk | grep GF128MUL   # CRYPTO_GF128MUL v6.12.112=- v6.18.55=-
---

**Why removing a dead entry is a no-op.** `KCONFIG` feeds two places, and an unknown
symbol is inert in both:
- `scripts/package-metadata.pl kconfig` writes each entry into the fragment that is
  merged into the kernel config (`=m`/`=<val>` if the package is selected, otherwise
  `# … is not set`). `olddefconfig` drops symbols that Kconfig doesn't define.
- The empty-package test in `include/kernel.mk` (~line 243) reads `$(CONFIG_X)` from
  `$(LINUX_DIR)/.config`, which never contains a dead symbol (see
  [[kmod-unavailable-kconfig-empty-package]]).

So a dead-entry cleanup needs neither a build nor a CI argument. The only question is
whether the symbol exists in *any* series the branch builds, which is the same test as in
[[kconfig-hack-promotes-select-only-symbols]]. A symbol present in only one series is not
dead, for example `REISERFS_FS` (6.12 only; upstream deleted it in v6.13 with
`fb6f20ecb121`) or `NFSD_V4_DELEG_TIMESTAMPS` (6.18 only, written `=n@ge6.18`).

**Recipe.** `out/openwrt/kmod-kconfig-symbol-sweep.sh <tree> <linux.git> <file.mk> [tags]`
defaults to the point releases in `target/linux/generic/kernel-*`. It prints only
symbols missing from at least one tag (`y` upstream, `ow` only from an OpenWrt
patch/files dir, `-` absent). It handles four traps that each produced false hits:
- ipvs Kconfig writes `config<TAB>IP_VS_DH`, so the pattern needs `config\s+`, not a
  literal space.
- netfilter.mk's `KCONFIG:=$(KCONFIG_IPT_CORE)` contains `CONFIG_IPT_CORE` as a
  substring. Anchor the match with `(^|[^A-Za-z0-9_])CONFIG_`.
- `$(CONFIG_…)` make conditions are often OpenWrt menu options, so the script reads
  only `KCONFIG:=`/`KCONFIG+=` blocks.
- Target patches and `target/linux/*/files*` add symbols too (`AG71XX_LEGACY`), not
  just `generic/`.

To check a commit message's "removed in linux-X.Y", look the symbol up at successive
tags in linux.git (`git grep -E '^\s*(menu)?config\s+SYM\s*$' <tag> -- '*Kconfig*'`).
The first tag where it is gone is the release that removed it. All five dates in #20592
were exact. The reviewer's earlier "dropped in 5.0" for `EXT4_ENCRYPTION` was one release
early: v5.0 still has it.

**Census on main, 2026-10-15 (6.12.112 / 6.18.55, after #20592):** 80 dead symbols remain
in `KCONFIG` blocks:
- usb.mk 24 (e.g. `USB_SERIAL_KEYSPAN_*`, `USB_OHCI`)
- video.mk 12
- netdevices.mk 10, including the literal typo `CONFIG_CONFIG_DWMAC_DWC_QOS_ETH=n`
- block.mk 6
- netsupport.mk 6
- the rest 1–4 each.

A recurring shape is an old name kept next to its successor:
`CONFIG_AUTOFS4_FS` beside `CONFIG_AUTOFS_FS`, and `CRYPTO_GF128MUL` beside
`CRYPTO_LIB_GF128MUL`. The `fs-autofs4` module is still `fs/autofs/autofs4.ko` under
`AUTOFS_FS`. Precedent cleanups: 71da76158e (kmod-pstore, merged by robimarko) and #20592.
