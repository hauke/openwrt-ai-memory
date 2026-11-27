---
name: kernel-config-refresh-verification
type: tooling
description: A `make kernel_oldconfig` refresh of a target `config-<X.Y>` is checkable without a toolchain. Every removed line must equal the generic value, be matched by `generic/config-filter`, or belong to a symbol whose `depends on` is unset (e.g. `CONFIG_LSM` needs `SECURITY`, which generic leaves unset). Every added line must be a pre-existing select-only symbol, or a genuinely new one.
learned: openwrt/openwrt#25502 (25.12 `47d1e9fc9a` "kernel: refresh kernel configs for riscv targets"), 2026-10-06
verified: git --git-dir=$LINUX_GIT show v6.12.112:security/Kconfig | grep -A2 '^config LSM$'   # depends on SECURITY; generic config-6.12 has "# CONFIG_SECURITY is not set"
---

`scripts/kconfig.pl - '>' <generic…> .config config-filter` (`LINUX_RECONF_DIFF` in
`include/target.mk`) writes a target file containing only the lines that differ from
generic, minus the `generic/config-filter` patterns. So a refresh commit that mostly
*deletes* lines can be verified line by line:

```sh
git show --format= <commit> | grep -E '^[-+](CONFIG|# CONFIG)' | while read -r l; do
  sym=$(echo "$l" | grep -oE 'CONFIG_[A-Za-z0-9_]+' | head -1)
  printf '%-50s | generic: %s\n' "$l" "$(grep -E "^(# )?$sym[= ]" target/linux/generic/config-<X.Y> | head -1)"
done
grep -n '<SYM>' target/linux/generic/config-filter        # RUSTC_*, CC_*, AS_* … are filtered
```

A removed line that equals generic is redundant. A removed line that is in `config-filter`
was never meant to be there. A removed line whose value *differs* from generic is the only
case that needs reading. On #25502 that was starfive's `CONFIG_LSM=""` against generic's
`"lockdown,yama,…"`. `config LSM` has `depends on SECURITY` (6.12 and 6.18), and
`CONFIG_SECURITY` is unset in generic, so the symbol never reaches `.config`. The line was
dead, and its removal changes nothing. Main dropped the same line for 6.18 in `910fe6ce7b`.

Added lines are usually hidden symbols that a driver `select`s, e.g. sifiveu's
`CLK_ANALOGBITS_WRPLL_CLN28HPC` (by `CLK_SIFIVE_PRCI`), `PCIE_DW_HOST` and `XZ_DEC_BCJ` (by
`XZ_DEC_RISCV`, overriding generic's `# … is not set`). If
`git grep -c "config <SYM>$" <OLD-tag>` finds them, they were selected before the bump too. The
line only records the existing state.

A config refresh that only *records* state is not bump-related. On a release branch it has no
`main` counterpart, so the bot's missing-`(cherry picked from …)` error needs a maintainer
`[allow cherry-pick]`. See [[release-branch-all-targets-one-kernel]] and
[[kconfig-hack-promotes-select-only-symbols]].
