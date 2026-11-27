---
name: b43-tools-host-build-facts
type: subsystem
description: tools/b43-tools — `PKG_DATE` is dead (version is `0~<sha8>`), two local patches the bump diff never shows, command-line `CFLAGS=` makes upstream CFLAGS/version edits no-ops, and the macOS CI job never builds it; plus the ~1 min byte-identical-binary check
learned: openwrt/openwrt#25500, 2026-09-30
verified: scripts/dl_github_archive.py with --subdir=b43-tools-0~448c90f7 reproduced main's PKG_MIRROR_HASH 980663ea…; `git grep PKG_DATE upstream/main` lists only tools/b43-tools/Makefile; ls /home/hauke/openwrt/dl/b43-tools-0~*
---

Facts about `tools/b43-tools/Makefile` that a source bump review needs, all checked
against the tree:

- **`PKG_DATE` is read by nothing.** Only `PKG_SOURCE_DATE` feeds
  `include/download.mk:13`, so `PKG_VERSION` is `0~<first 8 of PKG_SOURCE_VERSION>` and the
  tarball/subdir is `b43-tools-0~<sha8>.tar.zst` (the dl cache holds exactly those names).
  The variable has been dead since 142477e751 (2018, `PKG_VERSION:=019` → `PKG_DATE`). A
  wrong date in a bump is therefore harmless. Renaming it to `PKG_SOURCE_DATE` changes the
  subdir and so the `PKG_MIRROR_HASH`. When reproducing the hash by hand, use the `0~` subdir.
- **Two local patches that a 3-line bump diff never shows**: `patches/001-fw-dirname.patch`
  (`fwcutter/fwcutter.c`) and `patches/002-no_libfl.patch` (`assembler/main.c`, which adds
  `yywrap()`). The second is needed because the Makefile passes `LDFLAGS=` and thereby drops
  upstream's `LDFLAGS += -lfl`. Without it the assembler fails to link with
  `undefined reference to 'yywrap'`, so a scratch build that skips the patches fails on
  *both* revisions. Check with
  `git diff <old>..<new> -- fwcutter/fwcutter.c assembler/main.c` plus `patch -F0`.
- **`CFLAGS="$(HOST_CFLAGS) -include endian.h …"` on the make command line overrides every
  `CFLAGS ?=`/`+=` in the upstream Makefiles.** Upstream flag changes are therefore no-ops.
  So is fwcutter's `VERSION` (injected via `CFLAGS += -DFWCUTTER_VERSION_=…`): OpenWrt's
  `b43-fwcutter --version` prints the literal `FWCUTTER_VERSION_`. The assembler's
  `-DYYSTYPE="void *"` is dropped the same way, which is why `-Wno-error=int-conversion`
  (0c96d20bf9) is needed.
- **Only `b43-fwcutter` (mac80211 `broadcom.mk`), `b43-asm(.bin)` and `files/b43-fwsquash.py`
  are installed.** `disassembler/` and `ssb_sprom/` are never built.
- **CI coverage:** it is built only in the Linux-container tools job
  (`CONFIG_BUILD_ALL_HOST_TOOLS=y`), never in the macOS job. See
  [[tools-host-bump-scope-and-checks]].

Byte-identical check (~1 min): `git worktree add` both pins from a clone of
`mbuesch/b43-tools`, apply both patches, then with the configured clone's
`staging_dir/host/bin` first on `PATH` run
`make -C fwcutter CFLAGS="-O2 -I<staging>/host/include -include endian.h" QUIET_SPARSE=:`
and
`make -C assembler CFLAGS="… -Wno-error=int-conversion" LDFLAGS= QUIET_SPARSE=:`, then
`sha256sum` the binaries. For #25500 the gcc and clang outputs were identical across the
bump. The mirror hash goes through `dl_github_archive.py`; see [[pkg-mirror-hash-reproducible]].
