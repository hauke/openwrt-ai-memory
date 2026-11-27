---
name: arm-v7-feature-from-kernel-config
type: subsystem
description: on openwrt-24.10/25.12 the `arm_v7` FEATURE (→ `CONFIG_arm_v7`, `@arm_v7`) is derived from the merged *kernel* `CONFIG_CPU_V7`, so it leaks onto AArch64 subtargets (mvebu/cortexa53+cortexa72, imx/cortexa53, sunxi/cortexa53) and, on 25.12, the ARMv5 sunxi/arm926ejs; main derives it from `CPU_TYPE` since d223c88f57 (2026-09-10, on neither release branch)
learned: openwrt/openwrt#25534, 2026-10-22
verified: git show upstream/openwrt-24.10:include/target.mk | grep -n -B1 'FEATURES += arm_v7'; git show upstream/main:include/target.mk | grep -n -B3 'FEATURES += arm_v7'
---

**`arm_v7` means "the kernel config has `CPU_V7=y`" on the release branches, not "this
is a 32-bit ARMv7 userspace".** In `include/target.mk` on `openwrt-24.10` (lines 343–344) and
`openwrt-25.12` (lines 346–347), `ifneq ($(CONFIG_CPU_V7),)` adds `FEATURES += arm_v7`. The value
is read from `TMP_CONFIG`, which is `kconfig.pl` merging generic + target + subtarget
`config-<X.Y>` (`$(wildcard …)`, so missing files simply drop out). Several targets set
`CONFIG_CPU_V7=y` target-wide, and nothing in their AArch64 subtargets unsets it.

Subtargets where `arm_v7` disagrees with the real ISA (2026-10-22 sweep):

| branch | AArch64 with `arm_v7` | non-v7 `ARCH:=arm` with `arm_v7` |
|---|---|---|
| 24.10 (6.6) | mvebu/cortexa53, mvebu/cortexa72, imx/cortexa53, sunxi/cortexa53 | none |
| 25.12 (6.12) | same four | sunxi/arm926ejs (ARMv5 F1C100) |

So a Makefile test on `CONFIG_arm_v7` needs an `ARCH` guard on the release branches.
valgrind got one in `da415b6a69` (main), `5545740354` (25.12) and `b6fa907cb2` (24.10):
`ifeq ($(ARCH),arm)` around the `--host=armv7-…` override. That guard is complete on
24.10. On 25.12 it still lets sunxi/arm926ejs through. `@arm_v7` in a `DEPENDS` (valgrind,
ply) only widens selectability, which is harmless where `aarch64` is also listed.

**`main` is different.** `d223c88f57` ("targets: derive ARM ISA features from CPU_TYPE",
Daniel Golle, 2026-09-10) moved the derivation inside `ifneq ($(findstring arm,$(ARCH)),)`
and keys it on `CPU_TYPE` (`cortex-a% generic-armv7-a marvell-pj4`), and it added a
separate `arm_v6k`. The valgrind `ARCH` guard is therefore redundant on `main`. A fix that
relies on `d223c88f57` does not carry over to either release branch.

Sweep (≈5 s per branch; `b=<branch>`, run from a checkout so `scripts/kconfig.pl` exists):

```sh
for t in $(git ls-tree --name-only $b target/linux/ | sed 's|target/linux/||'); do
  mk=$(git show $b:target/linux/$t/Makefile 2>/dev/null) || continue
  kv=$(echo "$mk" | sed -n 's/^KERNEL_PATCHVER *:= *//p')   # tegra uses spaces
  ta=$(echo "$mk" | sed -n 's/^ARCH *:= *//p'); subs=$(echo "$mk" | sed -n 's/^SUBTARGETS *:= *//p')
  for s in ${subs:-generic}; do
    a=$(git show $b:target/linux/$t/$s/target.mk 2>/dev/null | sed -n 's/^ARCH *:= *//p')
    git show $b:target/linux/$t/config-$kv    > tc 2>/dev/null || : > tc
    git show $b:target/linux/$t/$s/config-$kv > sc 2>/dev/null || : > sc
    echo "$t/$s ${a:-$ta} $(perl scripts/kconfig.pl + tc sc | grep -c '^CONFIG_CPU_V7=y')"
  done
done
```

Pitfall: give `kconfig.pl` an *empty file* in place of a missing subtarget config.
Passing the nonexistent path with `2>/dev/null` prints nothing, which reads as "CPU_V7 unset".
imx/cortexa53 has no `config-6.6` and first looked clean that way.

See also [[aarch64-cpu-flags-and-gcc-target-pragmas]] and [[release-branch-toolchain-gates-backports]].
