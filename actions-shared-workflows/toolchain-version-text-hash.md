---
name: toolchain-version-text-hash
type: subsystem
description: since openwrt.git f866c69e9b (main, 2026-10-11) snapshot gcc --version carries toolchain-<hash>, not rNNNNN-<sha>; the revision lives in version.mk
learned: openwrt/actions-shared-workflows#138, 2026-10-13
verified: git -C <openwrt> show main:toolchain/gcc/common.mk | grep PKGVERSION; strings <toolchain>/bin/*-gcc.bin | grep -o 'OpenWrt GCC[^)]*'
---

On openwrt.git `main` since f866c69e9b ("toolchain: gcc: replace revision in
version with toolchain hash", committed 2026-10-11), GCC is configured with
`--with-pkgversion='OpenWrt GCC <ver> toolchain-<10-hex md5 over every file under toolchain/>'`.
`gcc --version` therefore no longer contains `rNNNNN-<sha>`. Any CI code that
greps `r[0-9]+-[0-9a-f]+` out of it silently falls back. The ccache
compiler_check step in `reusable_build.yml` falls back to `REV=HEAD`.

Snapshot toolchains on the CDN already carry it. The realtek/rtl838x build
r37213-02a3d72c96 has `toolchain-55f076e4f3`. f866c69e9b is **not** on
openwrt-23.05/24.10/25.12, so their release toolchains still embed the revision.

Consequence: on main the kernel's `CONFIG_CC_VERSION_TEXT` already stays the
same across snapshot toolchain rebuilds. It changes only when `toolchain/`
changes (25 commits in 6 months to 2026-10, of which 22 touched gcc/binutils).

Where the build revision is recorded instead, in every toolchain flavour:
- toolchain tarball: `<openwrt-toolchain-*>/version.mk`, which holds
  `REVISION:=r37213-02a3d72c96` (written by `target/toolchain/Makefile:59`)
- SDK: `<openwrt-sdk-*>/include/version.mk` (`target/sdk/Makefile:181`)
- toolchain container: the tarball `ADD`ed under `/external-toolchain/`
  (`.github/dockerfiles/Dockerfile.toolchain`)
- `snapshots/targets/<t>/<s>/version.buildinfo` on the CDN, for the whole build

To check without executing a downloaded binary, use `curl` → `sha256sum -c` →
`tar --zstd -x --wildcards '*/bin/*-gcc*'` into an empty directory, then
`strings -a …gcc.bin | grep -o 'OpenWrt GCC[^)]*'`. The rtl838x toolchain is
about 48 MB.

See also [[makeflags-override-dropped-by-openwrt-make]].
