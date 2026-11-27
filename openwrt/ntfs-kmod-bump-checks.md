---
name: ntfs-kmod-bump-checks
type: subsystem
description: package/kernel/ntfs (namjaejeon/linux-ntfs, out-of-tree kmod-fs-ntfs) bumps — hash via dl_github_archive.py, `EXTRA_KCONFIG` make vars reach Kbuild but not C `#ifdef` (WOF needs upstream d181c22's ccflags, else hard compile failure), CI compiles it only on 6.18 (x86/64 + malta), and a 6 s M= cross-build against the clone's prepared kernel tree checks both series
learned: openwrt/openwrt#25228, 2026-10-15
verified: grep -n 'ccflags-$(CONFIG_NTFS_FS_WOF_COMPRESSION)' <linux-ntfs checkout>/Makefile   # present from d181c22 (2026-09-21) on
---

**Hash.** `PKG_SOURCE_URL` is github.com with proto git, so the method is
`scripts/dl_github_archive.py` (see [[pkg-mirror-hash-reproducible]]). Run it with
`PATH=<clone>/staging_dir/host/bin:$PATH TMP_DIR=<scratch> python3 -I scripts/dl_github_archive.py --dl-dir=... --url=https://github.com/namjaejeon/linux-ntfs --version=<sha> --subdir=linux-ntfs-<YYYY.MM.DD>~<sha8> --source=<subdir>.tar.zst --hash=<hash> --submodules`.
It reproduced both `142b99c9…` (9e031cf4) and `8644abf3…` (fdfea0c9). The longest
repository path is 40 characters, so the long-path tar trap does not apply.
`PKG_SOURCE_DATE` is the committer date in the committer's (+0900) timezone, and
`PKG_RELEASE` has stayed at 1 across every bump since 4b3758e8be.

**`EXTRA_KCONFIG` is a set of make command-line variables, not kernel config.** Passed
through `MAKE_OPTS`, `CONFIG_X=y` selects objects in Kbuild (`ntfs-$(CONFIG_X) += …`).
It does **not** define the C macro. `#ifdef CONFIG_X` only sees `include/generated/autoconf.h`,
and the target kernel's config has no such symbol. Only the package's own Kbuild line
`ccflags-$(CONFIG_X) += -DCONFIG_X` bridges the two. For linux-ntfs that line arrived in
upstream d181c22 ("fix WOF out-of-tree build"). With it deleted,
`CONFIG_NTFS_FS_WOF_COMPRESSION=y` fails hard on 6.18 (`'NTFS_CODEC_LZX32K' undeclared`,
`-Werror=missing-prototypes`) rather than building half-on. So any pin that enables WOF must
contain d181c22. Check the same bridge for any other sub-option a future bump enables.
`CONFIG_NTFS_FS_POSIX_ACL` is derived from the kernel's own `CONFIG_FS_POSIX_ACL` the
same way.

**WOF's cost, at fdfea0c9 on aarch64.** It adds about +10.8 KB to `ntfs.ko` text+data
(246,400 → 257,203). Workspaces are `kvmalloc`ed lazily and freed at module exit, and WOF
inodes get `i_mode &= ~0222`, so the feature is read-only. For comparison,
`kmod-fs-ntfs3` leaves the equivalent `CONFIG_NTFS3_LZX_XPRESS` unset in
`generic/config-6.18`. Upstream's only CI workflow (`c-cpp.yml`) does not exercise WOF.

**CI coverage.** The kmod is compiled only by the core-package jobs (x86/64 and malta/be,
both 6.18 on main). The kernel jobs build only `package/linux` (see
[[ci-builds-one-subtarget-per-target]]). On main, at91, imx and tegra are still on 6.12,
so 6.12 compiles are the reviewer's job.

**Compile check, about 6 s per variant.** Use the M= recipe in
[[kernel-driver-compile-check-on-host]] against the clone's prepared filogic 6.18 tree,
with `CONFIG_NTFS_FS=m [CONFIG_NTFS_FS_WOF_COMPRESSION=y]`. For 6.12, run
`make x86_64_defconfig` and then `modules_prepare` (about 5 s) on a dl-cache tarball, and
build with `KBUILD_MODPOST_WARN=1`. Then sweep `nm -u ntfs.ko` against the
`EXPORT_SYMBOL` list. At fdfea0c9 every import was exported in 6.12.98.
