---
name: openwrt-cross-gcc-staging-dir-smoke-build
type: tooling
description: OpenWrt's cross gcc adds `$STAGING_DIR/usr/include` and `/usr/lib` to its search paths from the environment, so the clone's prebuilt toolchain plus a fake STAGING_DIR (symlinks + stub `.so`) cross-builds a package's userspace in seconds without building its deps; `make val.TARGET_CFLAGS` reads the exact flags from the read-only tree
learned: openwrt/openwrt#25535, 2026-10-04
verified: STAGING_DIR=<clone>/staging_dir/target-aarch64_cortex-a53_musl <clone>/staging_dir/toolchain-aarch64_cortex-a53_gcc-*_musl/bin/aarch64-openwrt-linux-musl-gcc -v -E -x c /dev/null 2>&1 | grep target-aarch64
---

The toolchain `gcc` in the clone's `staging_dir/toolchain-*` reads the `STAGING_DIR`
**environment variable**. It appends `$STAGING_DIR/usr/include` to the `<...>` search
list and finds `-l` libraries in `$STAGING_DIR/usr/lib`. Without the variable it warns
`environment variable 'STAGING_DIR' not defined` and fails to find `<pcap.h>`/`-lpcap`.
Do not take the mechanism from `toolchain/gcc/patches-*`; grepping them finds nothing.
It is configured in `toolchain/gcc/final/Makefile`.

Recipe for a host-side smoke build of target userspace, all in `$SCRATCHPAD`:

```sh
R=<clone>; TC=$R/staging_dir/toolchain-aarch64_cortex-a53_gcc-14.4.0_musl
S=$R/staging_dir/target-aarch64_cortex-a53_musl
# exact flags of that build tree (works read-only, ~1 s):
make -s -C $R/package/<area>/<pkg> TOPDIR=$R val.TARGET_CFLAGS val.TARGET_CPPFLAGS val.TARGET_LDFLAGS val.TARGET_CROSS
# fake staging: symlink what exists, add stubs for what doesn't
mkdir -p fs/usr/lib fs/usr/include
for f in $S/usr/lib/* $S/usr/include/*; do ln -sf $f fs/usr/${f#$S/usr/}; done
nm $R/staging_dir/host/lib/libelf.a | awk '$2=="T"{print "void "$3"(void){}"}' > stub.c
$TC/bin/aarch64-openwrt-linux-musl-gcc -shared -fPIC -o fs/usr/lib/libelf.so stub.c
cp $R/build_dir/host/elfutils-*/libelf/{libelf,gelf,nlist}.h fs/usr/include/
export STAGING_DIR=$PWD/fs PATH=$TC/bin:$PATH CFLAGS= LDFLAGS=   # both: include/toplevel.mk:45-46
```

**Export `LDFLAGS=` as well as `CFLAGS=`.** OpenWrt exports both, so an upstream
makefile's `LDFLAGS +=` is re-exported into every nested sub-make, host-tool ones
included. Leaving it unset hides failures. On #25536 the `kselftests-bpf` host
`libbpf.so` link failed only with `LDFLAGS` exported (see [[kselftests-bpf-flag-plumbing]]).
Also build every goal the package's `Build/Compile` names, not just the convenient one.

A stubbed library links but obviously does not run. What the recipe proves is that
everything compiles and links under the target's real `-Werror`/fortify/`-mcpu` flags,
and it shows which flags reach which compile line (`V=1`). The clone's build tree is
currently `mediatek/filogic` (aarch64 only), so there is no ARM32 hard-float toolchain to
reproduce float-ABI problems with; settle those from the kernel makefiles instead.

The clone also holds `toolchain-aarch64_generic_gcc-14.4.0_musl` and a built armsr/armv8 kernel
(2026-10-05). The kernel is enough to *run* aarch64 binaries, see [[aarch64-userspace-qemu-system-test-harness]].

**No fake staging needed when the dependency is already built.** If the clone's
`staging_dir/target-aarch64_cortex-a53_musl` already has the dependency, e.g. `libuuid` and
`libselinux`, set `STAGING_DIR` to it directly. It is read-only, which is fine because gcc only
reads it. An autotools package then configures, builds and `make install`s for real.
**Do not** put the clone's `staging_dir/host/bin` in `PATH` for this. Its relocated
`autoreconf` fails silently, while the system one works. Only `PKG_SOURCE` downloads need
`host/bin` (for `tar`/`mkhash`). See [[f2fs-tools-bump-checks]] (#25748, 2026-10-14).

See also [[kselftests-bpf-flag-plumbing]], [[kernel-driver-compile-check-on-host]],
[[aarch64-cpu-flags-and-gcc-target-pragmas]].
