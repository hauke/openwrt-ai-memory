---
name: makeflags-override-dropped-by-openwrt-make
type: subsystem
description: a VAR=value passed via MAKEFLAGS/$GITHUB_ENV does not reach kernel makes under package.mk (override MAKEFLAGS=) or $(_SINGLE); the kernel's own assignment wins
learned: openwrt/actions-shared-workflows#138, 2026-10-13
verified: grep -n 'override MAKEFLAGS=\|_SINGLE' <openwrt>/include/package.mk <openwrt>/include/host-build.mk <openwrt>/include/kernel-build.mk <openwrt>/include/image.mk
---

Putting `MAKEFLAGS=VAR=value` into `$GITHUB_ENV` makes `VAR` a command-line
variable for the top-level `make`. It survives `su buildbot -c` and reaches
`target/compile` → `KERNEL_MAKE`. It is lost in two places in openwrt.git:

- `include/package.mk` (`override MAKEFLAGS=`, unconditional) and
  `include/host-build.mk`. Every package build is affected, including the
  out-of-tree kmods in `package/kernel/*` that run `$(KERNEL_MAKE) M=… modules`.
- `$(_SINGLE)` (`export MAKEFLAGS= ;`). It is used in `include/kernel-build.mk`
  (`dtb:` → `scripts_dtc`, `oldconfig`/`menuconfig`), in
  `include/kernel-defaults.mk:131` (`headers_install`), and in `include/image.mk:21`,
  which overrides `MAKE` for the whole image context.

Below either point, `VAR` arrives only as an exported environment variable. A
plain makefile assignment (`VAR = …`, origin "file") beats it. GNU make 4.4.1
test: the direct sub-make sees the command-line value; under `override MAKEFLAGS=`
and under `_SINGLE` the makefile's own value wins.

Applied to the kernel's `CC_VERSION_TEXT` (checked on Linux 6.18.55, tinyconfig plus
`modules_prepare`, about one minute from `/home/hauke/openwrt/dl`):
- An extmod build prints "warning: the compiler differs from the one used to
  build the kernel". There is no resync, because `may-sync-config` is empty for
  `KBUILD_EXTMOD`.
- A full-tree target such as `scripts_dtc` prints `SYNC include/config/auto.conf`.
  It rewrites `.config` and `autoconf.h` and touches `include/config/CC_VERSION_TEXT`,
  so the next make with the override rebuilds every object.

Kernel side: `CC_IS_GCC`/`GCC_VERSION` come from `cc-version.sh $(CC)` on ≥5.13,
so overriding the text does not break compiler detection on 5.15–6.18. On 5.10,
`CC_IS_GCC` greps the text for "gcc".

See also [[toolchain-version-text-hash]], [[shared-workflow-consumers]].
