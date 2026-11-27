---
name: kernel-driver-compile-check-on-host
type: tooling
description: a single kernel .o from a target patch series compiles on the host in ~2 min with allnoconfig + COMPILE_TEST — but copy target/linux/generic/files/* AND files-<X.Y>/* in first or allnoconfig dies on mtdsplit/Kconfig (any version) or rtl8261n/Kconfig (6.12); CORRECTED: the clone's staging_dir has aarch64 cross toolchains, so an unpatched driver cross-compiles in ~5 s against the target's real merged config; an out-of-tree kmod package builds a real .ko in ~6 s via M= against the clone's prepared build_dir kernel tree (Module.symvers + WERROR)
learned: openwrt/openwrt#24755, 2026-08-29; files-<X.Y> added openwrt/openwrt#24832, 2026-08-30; cross-toolchain correction openwrt/openwrt#24443, 2026-10-13; M= prepared-tree recipe openwrt/openwrt#25228, 2026-10-15
verified: make allnoconfig  # generic/files missing -> "can't open file drivers/mtd/mtdsplit/Kconfig"; on 6.12 with only generic/files -> "drivers/net/phy/Kconfig:434: can't open file drivers/net/phy/rtl8261n/Kconfig"
---

When a PR adds a driver as a target patch, CI often never compiles it (see
[[ci-builds-one-subtarget-per-target]]). The host `gcc` is enough for the object itself:

CORRECTED (#24443, 2026-10-13): cross toolchains **are** available. The clone's
`staging_dir/toolchain-*` is readable. It held `aarch64_generic_gcc-14.4.0_musl`,
`aarch64_cortex-a53_gcc-14.4.0_musl` and `aarch64_cortex-a76_gcc-{13.3,14.4}`. Run
`ls` first, because which ones are present depends on what the clone has built.
With the target's real merged config (built as in
[[kmod-unavailable-kconfig-empty-package]], plus `CONFIG_WERROR=y` to match CI), an
unpatched driver compiles in ~5 s from the vanilla tarball:
`STAGING_DIR=<clone>/staging_dir make -C $K O=$O ARCH=arm64
CROSS_COMPILE=<clone>/staging_dir/toolchain-aarch64_generic_gcc-14.4.0_musl/bin/aarch64-openwrt-linux-musl-
drivers/char/tpm/tpm_crb.o`. Without `STAGING_DIR` the toolchain wrapper warns.
Then `aarch64-openwrt-linux-musl-nm -u` on the `.o` lists the module's imports, and
grepping `EXPORT_SYMBOL` for them settles whether a kmod's `DEPENDS` is complete.

**Out-of-tree kmod packages: M= against the clone's *prepared* kernel tree** (#25228,
2026-10-15). `<clone>/build_dir/target-*/linux-<t>_<s>/linux-<ver>` is a fully built
tree. It has `.config`, `include/config/auto.conf`, `Module.symvers` and the
`scripts/mod/modpost` binary, and at the time held filogic 6.18.52 and armsr 6.18.44.
Run `ls -d <clone>/build_dir/target-*/linux-*/linux-*` to see what is there. Although it
is read-only, `make -C <tree> M=<scratch-src> ARCH=arm64
CROSS_COMPILE=<toolchain>/bin/aarch64-openwrt-linux-musl- KBUILD_HAVE_NLS=no
cmd_syscalls= NOSTDINC_FLAGS="-nostdinc -isystem $(<gcc> -print-file-name=include)"
<EXTRA_KCONFIG vars> modules` writes only into M. It builds a real `.ko` in about 6 s,
with the tree's `CONFIG_WERROR=y` and a full modpost symbol resolution (`STAGING_DIR`
exported). This mirrors `KERNEL_MAKE` + `MAKE_OPTS` closely enough for a compile verdict.
See [[ntfs-kmod-bump-checks]].

The allnoconfig/COMPILE_TEST recipe below still applies when the driver comes from
OpenWrt patches, or when host-arch coverage is enough:

    tar xf /home/hauke/openwrt/dl/linux-<ver>.tar.xz -C "$SCRATCHPAD"
    cd "$SCRATCHPAD/linux-<ver>"
    cp -r <openwrt>/target/linux/generic/files/* .        # <- do this before allnoconfig
    cp -r <openwrt>/target/linux/generic/files-X.Y/* .    # <- and this, if the dir exists
    for p in <openwrt>/target/linux/generic/{backport,pending,hack}-X.Y/*.patch \
             <openwrt>/target/linux/<plat>/patches-X.Y/*.patch; do patch -p1 -F0 -i "$p"; done
    make allnoconfig
    ./scripts/config -e MODULES -e OF -e COMPILE_TEST -e <deps...> -m <THE_SYMBOL>
    make olddefconfig && make -j16 drivers/<sub>/<driver>.o

The `generic/files` copy is the non-obvious step: the OpenWrt generic patches
add `source "drivers/mtd/mtdsplit/Kconfig"` to `drivers/mtd/Kconfig`, and the
file it names lives in `target/linux/generic/files/`, so kconfig aborts without
it. There is a second, version-specific tier — `target/linux/generic/files-6.12/`
holds `drivers/net/phy/rtl8261n/`, sourced by a patched `drivers/net/phy/Kconfig`
— so copy `files-<X.Y>/` too or `allnoconfig` dies the same way one directory
later. Everything else is stock: about 90 s from tarball to the object, and it
catches the missing-header / renamed-API breakage that a driver lifted off a
mailing list for an older kernel usually has. It also works for a *generic* hack
patch, not just a target driver — e.g. `drivers/gpio/gpiolib-of.o` for
`800-GPIO-add-named-gpio-exports.patch`, which CI never compiles because the code
sits behind `CONFIG_GPIO_SYSFS`.

The same tree then answers DTS questions — `cpp -nostdinc -I include
-I arch/<arch>/boot/dts -undef -D__DTS__ -x assembler-with-cpp <board>.dts`
piped into `dtc -I dts -O dts -i arch/<arch>/boot/dts` — and kernel-source
questions about the exact point release the target pins.

See also [[kernel-patch-apply-check-without-buildroot]].
