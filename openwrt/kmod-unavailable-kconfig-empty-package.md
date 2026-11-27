---
name: kmod-unavailable-kconfig-empty-package
type: subsystem
description: a KernelPackage whose KCONFIG symbol is unreachable on a selected subtarget builds an *empty* package with a WARNING, never a failure — so an ACPI-only driver gated on plain `TARGET_armsr` ships empty on armsr/armv7 (arch/arm has no ARCH_SUPPORTS_ACPI despite armsr/config-6.18 `CONFIG_ACPI=y`), and CI, which builds only armsr/armv7, stays green; gate with `TARGET_armsr_armv8`
learned: openwrt/openwrt#24443, 2026-10-13
verified: sed -n '243,270p' include/kernel.mk; git --git-dir=<linux.git> show v6.18.55:arch/arm/Kconfig | grep -c 'select ARCH_SUPPORTS_ACPI'  # 0
---

`include/kernel.mk` `KernelPackage` decides at parse time from
`-include $(LINUX_DIR)/.config` (line ~193), i.e. the config *after* kbuild's
syncconfig has dropped unreachable symbols. If none of the `KCONFIG` symbols is
`m`/`y` there, the package takes the `else` branch (~line 263):
`WARNING: kmod-<x> is not available in the kernel config - generating empty package`
and `install` is `true`. The `ERROR: module '…' is missing` path only fires when the
symbol *is* set but the `.ko` is absent (e.g. wrong `FILES` path).

Consequence: a too-wide `DEPENDS:=@TARGET_<t>` never breaks a build. With
`CONFIG_ALL_KMODS=y` (buildbots and the kernel CI jobs, see
[[ci-builds-one-subtarget-per-target]]) it publishes a useless empty kmod for the
subtarget where the driver can't exist, and the CI job for that subtarget passes.

The armsr case specifically: `ACPI` `depends on ARCH_SUPPORTS_ACPI`, which in
v6.18.55 only arm64, x86, loongarch and riscv select. `target/linux/armsr/config-6.18`
sets `CONFIG_ACPI=y` target-wide, but armsr/armv7 (`ARCH:=arm`) silently drops it,
so every `depends on ACPI` driver (`TCG_CRB`, `I2C_HID_ACPI`, …) is unreachable
there. In-tree precedent for the right gate: `kmod-i2c-hid-acpi`,
`DEPENDS:=@TARGET_armsr_armv8||TARGET_loongarch64||TARGET_x86`
(`package/kernel/linux/modules/i2c.mk`). All four x86 subtargets (64, generic, legacy,
geode) set `CONFIG_ACPI=y` in their own `config-6.18` even though
`x86/config-6.18` has it unset, so plain `TARGET_x86` is fine.
Kernel CI builds armsr/**armv7** (alphabetically first) and never armv8, so for
an armsr kmod the green job is the subtarget where it's dropped.

Check reachability per subtarget in ~2 s without a buildroot, on the vanilla
tarball. Merge the configs the way `LINUX_CONF_CMD` does: **n−1 leading `+`**,
via `__linux_confcmd` in `include/target.mk`. A single `'+'` before three files
does not merge all three. Then:

    perl scripts/kconfig.pl + + target/linux/generic/config-6.18 \
        target/linux/<t>/config-6.18 target/linux/<t>/<sub>/config-6.18 > $O/.config.target
    printf 'CONFIG_TCG_TPM=m\nCONFIG_TCG_CRB=m\n' > $O/override
    perl scripts/kconfig.pl 'm+' '+' $O/.config.target /dev/null $O/override > $O/.config
    make -C $K O=$O ARCH=<arm|arm64|x86_64|i386> olddefconfig; grep CONFIG_TCG_CRB $O/.config

This is valid only if no OpenWrt patch touches the relevant Kconfig. Check with
`grep -l <path> target/linux/generic/*-6.18/* target/linux/<t>/patches-6.18/*`.
See [[kernel-driver-compile-check-on-host]] for compiling the object from the same
`$O`.
