---
name: ramips-mt7620-uboot-cross-build
type: tooling
description: The official ramips/mt7620 snapshot toolchain cross-builds U-Boot 2026.07 SPL with system pylibfdt and staged OpenWrt host crypto libraries
learned: openwrt/openwrt#25670, 2026-11-22
verified: make O=<out> CROSS_COMPILE=mipsel-openwrt-linux-musl- NO_PYTHON=1 u-boot-with-spl.bin with OpenWrt 15.3.0 snapshot GCC and both LTE3301 defconfigs
---

The official `snapshots/targets/ramips/mt7620/` directory publishes an
x86-64 toolchain archive even when the harness mounts no MIPS toolchain.
Verify its entry in `sha256sums`, extract it into scratch, then add
`toolchain-mipsel_24kc_gcc-*/bin` to PATH and set `STAGING_DIR` to a scratch
directory for the compiler wrapper.

The patched U-Boot 2026.07 build on the harness host used
`HOSTCFLAGS="-I$host/include -std=gnu11"`,
`HOSTLDFLAGS="-L$host/lib"`, and both `PKG_CONFIG_PATH` and
`PKG_CONFIG_LIBDIR` set to `$host/lib/pkgconfig`. Here `host` is the mounted
OpenWrt clone's `staging_dir/host`. That selects OpenWrt's staged libcrypto and
avoids missing ENGINE symbols with system OpenSSL 4.1.

MT7620 SPL uses dtoc, which needs a working pylibfdt even with `NO_PYTHON=1`.
The sandbox's installed `python3 -c 'import libfdt'` worked. Passing
`NO_PYTHON=1` from a clean U-Boot output directory uses the installed
binding and avoids the bundled binding's SWIG 4.5.1 errors. If retrying in an
output directory from an earlier failed build, remove the generated
`scripts/dtc/pylibfdt/libfdt.py` there so it no longer shadows the system module.
Neither workaround changes the target sources or defconfigs.

See also [[uboot-defconfig-verify-without-toolchain]] and
[[uboot-imx-bundled-dtc-host-build]].
