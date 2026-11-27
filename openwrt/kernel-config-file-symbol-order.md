---
name: kernel-config-file-symbol-order
type: false-positive
description: target `config-<X.Y>` files are sorted by symbol name (`scripts/kconfig.pl` does `sort keys %config`), so a whole-line `sort -c` reports bogus "disorder" (e.g. `H6=y` before `H616=y`) in about half of them; check with the symbol-only sort or a kconfig.pl round trip
learned: openwrt/openwrt#25625, 2026-10-06
verified: for f in $(git ls-files 'target/linux/*config-6.12'); do ./scripts/kconfig.pl $f | cmp -s - $f || echo $f; done
---

`scripts/kconfig.pl` writes config files with `foreach my $config (sort keys %config)`.
The sort key is the bare `CONFIG_FOO` name, compared byte by byte, and the `=y` or
`is not set` suffix plays no part. A whole-line `sort -c` sorts on the suffix as well, and
`=` (0x3D) sorts after digits. `CONFIG_PINCTRL_SUN50I_H6=y` followed by
`CONFIG_PINCTRL_SUN50I_H616=y` is therefore correct, yet `sort -c` reports it as a
disorder.

Measured on `openwrt-25.12` (2026-10-06), across the 93 `target/linux/*config-6.12` files:

- **45** fail a whole-line `LC_ALL=C sort -c`, so that check is useless here;
- **2** fail a symbol-only sort, and only these two differ on a `kconfig.pl` round trip:
  `airoha/an7581` (`UNMAP_KERNEL_AT_EL0`) and `mediatek/mt7629`
  (`NVMEM_LAYOUT_ASCII_ENV`). Both are pre-existing, so neither should be blamed on a PR
  that merely touches the file.

Two checks that answer "is the added line where it belongs":

```sh
grep '^CONFIG_\|^# CONFIG_' <file> | sed -E 's/^# //; s/[= ].*//' | LC_ALL=C sort -c
./scripts/kconfig.pl <file> | cmp - <file>
```

See also [[sunxi-pinctrl-per-subtarget]].
