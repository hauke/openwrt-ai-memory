---
name: f2fs-tools-bump-checks
type: subsystem
description: f2fs-tools bumps — git.kernel.org cgit snapshots still serve and are byte-stable (1.16.0 still matches its 2023 PKG_HASH), libf2fs soname = LIBF2FS_CURRENT−AGE (1.17.0 → .so.11), f2fs_io is always built and needs <linux/falloc.h> on musl since c05ab34, no InstallDev so HAVE_LIBSELINUX struct-layout "ABI" patches are inert, the musl lseek64 cache var is dead from 1.17.0, and a ~1 min aarch64 cross-build of both variants
learned: openwrt/openwrt#25748, 2026-10-14
verified: curl -s -o /dev/null -w '%{http_code}' https://git.kernel.org/pub/scm/linux/kernel/git/jaegeuk/f2fs-tools.git/snapshot/f2fs-tools-1.16.0.tar.gz  (200; sha256 = 208c7a07…, the 1.16.0 PKG_HASH)
---

**Source.** cgit `…/jaegeuk/f2fs-tools.git/snapshot/f2fs-tools-<ver>.tar.gz` answered
200 to both curl and wget on 2026-10-14. Three fetches of 1.17.0 gave identical bytes
(`1dbc89ad…`), and the 1.16.0 snapshot still reproduces its 2023 `PKG_HASH` byte for byte.
libtraceevent and libtracefs use the same git.kernel.org `snapshot/` endpoint on main. A
"snapshots are gone (403)" claim needs re-testing before it is accepted as a reason to
switch to `PKG_SOURCE_PROTO:=git`. Either source gives a `diff -r`-identical tree.

Upstream tag names are inconsistent: `v1.16.0` is annotated, `1.17.0` is lightweight with no
`v`. Run `git ls-remote <url> 'refs/tags/*'` before trusting `PKG_SOURCE_VERSION:=$(PKG_VERSION)`
or `v$(PKG_VERSION)`. A clone from git.kernel.org takes about 1 s.

**ABI.** `lib/Makefile.am` uses `-version-info $(LIBF2FS_CURRENT):…:$(LIBF2FS_AGE)` from
`configure.ac` (`AC_SUBST(LIBF2FS_CURRENT, N)`), so the soname is `.so.<CURRENT−AGE>`. It was
10 in 1.16.0, while OpenWrt's `ABI_VERSION` lagged at 6, and 11 in 1.17.0. `libf2fs_format.so`
(`FMT_CURRENT`) is built but never packaged, and `mkfs.f2fs` does not link it.

**Headers are never staged.** The package has no `Build/InstallDev`. Upstream's `make install`
puts `f2fs_fs.h` in `include/` (`mkfs/Makefile.am`), but it never reaches staging_dir, and no
OpenWrt repo uses libf2fs. The shared struct is the global `struct f2fs_configuration c`
(`lib/libf2fs_io.c`). All translation units of a variant read `HAVE_LIBSELINUX` from one
`config.h`. The default variant is `--without-selinux`, which gives `#undef`; the selinux
variant gives `#define` once libselinux is staged. A local patch that "fixes the selinux_opt
ABI" therefore protects nothing in-tree.

**musl.** `tools/Makefile.am` has `SUBDIRS = f2fs_io` unconditionally. Since upstream c05ab34
("f2fs_io: expend fallocate command", in 1.17.0), `f2fs_io.c` uses
`FALLOC_FL_{COLLAPSE,INSERT,ZERO}_RANGE`. musl's `<fcntl.h>` defines only `KEEP_SIZE` and
`PUNCH_HOLE`, so the *whole package* fails to build on musl until `<linux/falloc.h>` is included.
Upstream b15b6cc ("convert to lseek() and kill lseek64", in 1.17.0) left no `lseek64` anywhere,
so the Makefile's musl `ac_cv_func_lseek64=yes` (8f455f7c5e) is dead from 1.17.0.
`ac_cv_file__git=no` was already dead in 1.16.0, because `configure.ac` uses `test -d .git`.

**Cross-build both variants in about a minute.** The clone's
`staging_dir/target-aarch64_cortex-a53_musl` has real `libuuid` and `libselinux`. Set
`STAGING_DIR=<that dir>` and `PATH=<toolchain>/bin:$PATH`, run the **system** `autoreconf -fi`,
then `./configure --host=aarch64-openwrt-linux` with the Makefile's `CONFIGURE_ARGS`/`VARS`,
`make` and `make install DESTDIR=`. Drop `--without-selinux` for the selinux variant. Check the
result with `readelf -d` (SONAME/NEEDED) and `grep HAVE_LIBSELINUX config.h`. A control tree
without the patch under test shows whether that patch is load-bearing. See
[[openwrt-cross-gcc-staging-dir-smoke-build]] and [[package-version-bump-verification]].
