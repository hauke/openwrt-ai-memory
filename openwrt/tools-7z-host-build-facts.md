---
name: tools-7z-host-build-facts
type: subsystem
description: tools/7z builds only `7zr` (formats 7z/Split/lzma/lzma86/xz/Hash, so per-handler CVEs mostly miss it but XZ ones hit); its only consumer is realtek's compress-only `Build/7z` and there is no feed package; it has been built at -O0 since 3c3614cec4; plus the ~2 min hash/refresh/build/byte-identical-output check
learned: openwrt/openwrt#25597 (7z 25.01 -> 26.03), 2026-10-05
verified: gh api repos/ip7z/7zip/releases/tags/26.03 --jq '.assets[]|{name,digest}'; `7zr i` on a scratch build; grep -n '+= 7z' tools/Makefile; git grep -n 7zr -- target
---

**What OpenWrt builds.** `HOST_MAKE_PATH:=CPP/7zip/Bundles/Alone7z`, so the result is `7zr`
and nothing else. At 26.03, `7zr i` lists exactly these formats: `7z`, `Split`, `lzma`,
`lzma86`, `xz`, `Hash`. The objects include `XzDec/XzHandler/XzIn.o`. They include **no**
SquashFS, NTFS, UEFI, UDF, WIM, Ar, ISO, Zip, Rar, Cab or Tar handler (164 objects).

So map each changelog CVE to its handler before calling it relevant. For 26.01–26.03, eight
of ten CVEs were in handlers that `7zr` does not contain, and one was Windows
Mark-of-the-Web. The one that does hit `7zr` is 26.02's XZ heap overflow, CVE-2026-14266
(`C/XzDec.c` `MixCoder_Code()`). The upstream changelog is
`https://www.7-zip.org/history.txt`, also shipped as `DOC/src-history.txt`.

**Exposure.**
- The only consumer is `Build/7z` in `target/linux/realtek/image/Makefile`, which runs
  `7zr a … -t7z -m0=lzma` on the kernel it just built, for H3C images. It never extracts
  untrusted input.
- The tool is gated by `tools-$(if $(CONFIG_BUILD_ALL_HOST_TOOLS)$(CONFIG_TARGET_realtek),y)`.
  So the macOS CI job (mediatek defconfig) never builds it, as described in
  [[tools-host-bump-scope-and-checks]].
- `openwrt/packages` has no 7-Zip package (master tree, 7840 paths), so a 7z CVE has no
  shipped copy anywhere.

**`PKG_HASH`**: the `ip7z/7zip` GitHub release for tag `NN.NN` carries
`7zNNNN-src.tar.xz`. Its `digest` equals the file at `https://7-zip.org/a/`, which gives an
independent check without downloading. This held for both 25.01 and 26.03.

**Patches** are CRLF-bodied, and have been headerless since `3c3614cec4` (2023). Regenerate
with `diff -up --label a/<f> --label b/<f>` against the pristine tarball; for #25597 the
result was byte-identical. The tarball has no top-level directory
(`TAR_OPTIONS := -C $(HOST_BUILD_DIR)`), so extract it into an empty dir. Since at least
25.01, upstream guards `pthread_attr_setaffinity_np` with `__GLIBC__` itself, so
`7-zip-musl.patch` is partly redundant. It now mainly enables the post-create
`pthread_setaffinity_np`.

**Built at -O0.** `7-zip-flags.patch` drops `-O2` from `CFLAGS_BASE`. Upstream's
`CPP/7zip/7zip_gcc.mak:172` then assigns `CFLAGS = …` with a plain `=`, which overrides
the `CFLAGS="$(HOST_CFLAGS)"` environment variable that `HOST_MAKE_VARS` exports. The
compile lines therefore carry no `-O` flag. Measured: 1.40 s vs 0.85 s on 8 MB, identical
output. Passing `CFLAGS_BASE_LIST="-c -O2"` on the make command line restores it.

**Check recipe (~2 min).**
1. Extract the old tarball from the dl cache and the new one from 7-zip.org.
2. Apply both patches with `patch -p1 -F0`.
3. In `CPP/7zip/Bundles/Alone7z`, run
   `CFLAGS="-O2 -pipe" CXXFLAGS="-O2 -pipe" LDFLAGS= make -j16 -f makefile.gcc`.
4. Run `7zr a x.7z -t7z -m0=lzma in.bin` with both binaries on the same `touch -d`-fixed
   input.

25.01 and 26.03 produce byte-identical archives, so realtek H3C images do not move across
such a bump.

**24.10 backport verification (2026-10-27, #26209).** The same recipe also
works with the 24.10 patch set: both 25.01 and 26.03 build on Linux, and
`7zr a … -t7z -m0=lzma` gives identical bytes on a fixed-timestamp ~4 MiB
patterned input; both archives pass `7zr t`. Regenerating the musl patch
requires concatenating diffs for **both** `C/Threads.c` and `C/Threads.h`;
the complete result is byte-identical to the refreshed patch.
