---
name: elfutils-bump-checks
type: subsystem
description: package/libs/elfutils bumps — PKG_HASH via sourceware's `ftp/<ver>/sha512.sum` (no GitHub assets), patch 005 drops `src/` from SUBDIRS so new eu-* tools (e.g. C++20 eu-stackprof in 0.196) are never built, `tools/elfutils` is an independent older pin, and 4/5 local patches are legitimately headerless
learned: openwrt/openwrt#25387 (elfutils 0.195 -> 0.196), 2026-09-26
verified: curl -sL https://sourceware.org/elfutils/ftp/<ver>/sha512.sum; grep -n SUBDIRS package/libs/elfutils/patches/005-build_only_libs.patch
---

- **Hash**: elfutils has no GitHub release assets. Download
  `https://sourceware.org/elfutils/ftp/<ver>/elfutils-<ver>.tar.bz2` into scratch.
  Compare its sha512 against `…/<ver>/sha512.sum` and its sha256 against `PKG_HASH`.
  The dl cache usually lacks a brand-new version.
- **New upstream tools are irrelevant.** `005-build_only_libs.patch` cuts `SUBDIRS` down
  to the libraries (`… libdwfl_stacktrace libdw libasm`). Anything under `src/`,
  `debuginfod/`, `tests/` or `po/` is never compiled, so new optional configure probes
  (0.196: `enable_stackprof=auto`, which needs C++20, json-c and `perf_event.h`)
  cannot break the build.
- **ABI**: sonames are fixed at `.so.1`. Check `libelf/libelf.map` and `libdw/libdw.map`
  for removed symbols. Additive `ELFUTILS_<ver>` nodes are the normal case, and
  `ABI_VERSION:=1` then stays.
- **Configure switches**: the Makefile passes `--without-{bzlib,lzma,zstd}`, which are
  `eu_ZIPLIB(...)` in `configure.ac`, not `[bzlib]` `AC_ARG_WITH`. Grep for `eu_ZIPLIB`.
- **`tools/elfutils` is a separate pin** (0.192 while the package is at 0.195/0.196),
  with its own patch series. A package bump is not expected to touch it.
- **Bot "missing Git header" on 003** is noise. 003, 005, 100 and 101 are headerless
  diffs; only 006 has a `From <sha>` header. Refresh with `make package/elfutils/refresh`;
  the `diff -up` regeneration from [[quilt-refresh-hunk-header-context]] reproduces 003
  byte-exactly.

General bump procedure: [[package-version-bump-verification]].
