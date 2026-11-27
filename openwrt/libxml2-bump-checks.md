---
name: libxml2-bump-checks
type: subsystem
description: libxml2 bumps — PKG_HASH via GNOME's `.sha256sum` beside the tarball (dl cache lacks 2.15.3+), soname = major + LIBXML_MINOR_COMPAT (14) = 16, readline only probed under LIBXML2_WITH_READLINE, six legacy options upstream no longer reads, and 25.12 sits on 2.15.1
learned: openwrt/openwrt#25800 (libxml2 2.15.3 -> 2.15.4), 2026-10-11
verified: curl -sSfL https://download.gnome.org/sources/libxml2/2.15/libxml2-2.15.4.sha256sum; grep -n 'LIBXML_MINOR_COMPAT\|check_library_exists' libxml2-2.15.4/CMakeLists.txt
---

**Hash.** GNOME publishes `libxml2-<v>.sha256sum` next to each tarball at
`https://download.gnome.org/sources/libxml2/<maj.min>/`. It covers both the `.tar.xz`
and the `.news` file, so you can check `PKG_HASH` in one curl. The local dl cache stops
at 2.15.1, so fetch both tarballs into `$SCRATCHPAD`.

**Changelog.** `libxml2-<v>.news` is in the same directory. Since 2.15.4 it has a
`### Security` section; that release has no CVE IDs. GitLab tags are listed via
`https://gitlab.gnome.org/api/v4/projects/GNOME%2Flibxml2/repository/tags`.

**ABI.** `CMakeLists.txt` sets `LIBXML_MINOR_COMPAT 14`, so the soname is
`2 + 14 = libxml2.so.16`. That matches `ABI_VERSION:=16` and holds for every 2.15.x.
Diff `include/libxml/` with `-x Makefile.in`: automake regeneration noise shows up there,
while the real changes in 2.15.4 were in `include/private/` only.

**Options (as of 2.15.4 and master 2026-10).** These are no longer read and only become
`:UNINITIALIZED` cache entries: `LIBXML2_WITH_FTP`, `_LZMA`, `_MEM_DEBUG`, `_RUN_DEBUG`,
`_TREE` and `_XPTR_LOCS`. `HAVE_LIBREADLINE`/`HAVE_LIBHISTORY` are probed only inside
`if(LIBXML2_WITH_READLINE)`, which defaults to OFF, so readline from `staging_dir` cannot
be linked opportunistically. `CMakeLists.txt` has no lzma reference and `xzlib.c` is gone.
This was checked at binary level on #25800 (2026-10-13). The sandbox host ships
`libreadline`, `libhistory` and `liblzma` with headers. A native build with the trimmed
options gives `xmllint` NEEDED = `libxml2 libz libc` only. The positive control,
`-DLIBXML2_WITH_READLINE=ON -DLIBXML2_WITH_HISTORY=ON`, adds `libreadline.so.8` and
`libhistory.so.8`, which proves the environment would detect them.
`libxml2-utils` therefore needs no `+libreadline`. Options whose default differs from what OpenWrt wants:

- `ISO8859X`, `MODULES` and `TESTS` default to ON.
- `ZLIB` is a `cmake_dependent_option` that defaults to OFF.
- On the host, `PROGRAMS` must be OFF.

The target needs `PROGRAMS` ON (the default), because `libxml2-utils` and `InstallDev`
copy `xmllint`/`xmlcatalog`. #25800 trimmed the Makefile to exactly that set, and that
trim is proven a no-op (see [[package-version-bump-verification]] for the recipe).

**Consumers in core.** Only `gettext-full`, as a target dep and through `libxml2/host`.

**Branches.** `openwrt-25.12` is on 2.15.1 and `openwrt-24.10` on 2.14.5. A main bump
picks onto 25.12 only after `43ee70c53f` (2.15.3); check this with chained
`merge-tree --merge-base`, as in [[tools-host-bump-scope-and-checks]].
