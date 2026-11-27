---
name: libubox-bump-checks
type: subsystem
description: libubox bumps. 25.12 tracks libubox's own `openwrt-25.12` branch with a frozen `PKG_ABI_VERSION:=20260213`, so a bump needs an empty `*.h` diff. `PKG_SOURCE_DATE` is the committer's local date (27/27 since 2023). The hash reproduces with `make -C package/libs/libubox download`. A ~1 min host harness runs the `tests/test-*.c` regressions with an ASan twin. As of 2026-11-04 the 25.12 branch lacks master's `9b48801` and the 2026-07-08 UAF batch, and 24.10 (`49056d17`, no patches/) has no libubox branch at all.
learned: openwrt/openwrt#26429, 2026-11-04
verified: git ls-remote https://git.openwrt.org/project/libubox.git; git -C harness/repos/libubox diff <old> <new> -- '*.h'; git show upstream/openwrt-25.12:package/libs/libubox/Makefile | grep ABI
---

`package/libs/libubox` pins `$(PROJECT_GIT)/project/libubox.git`, which is the sibling checkout
`harness/repos/libubox`. Its branches are `master`, `openwrt-25.12` and `lede-17.01`. There
is **no** `openwrt-24.10` branch. Use `git ls-remote` against git.openwrt.org to confirm
HEAD, because the checkout can lag.

**Branch pins.**
- **main** follows libubox `master` with `PKG_ABI_VERSION:=$(call abi_version_str,$(PKG_SOURCE_DATE))`.
- **25.12** follows libubox's `openwrt-25.12` branch, starting with `7b8ce1e095` on
  2026-06-19. Subjects read "libubox: update to Git openwrt-25.12 (<date>)". The ABI is
  frozen at `PKG_ABI_VERSION:=20260213` by `008e51950b` (ImageBuilder/ASU coherence for the
  stable release). Before accepting the freeze, check that
  `git diff <old> <new> -- '*.h'` is empty.
- **24.10** is at `49056d17` (2025-07-23) with `PKG_SOURCE_DATE_ABI`. It has no `patches/`
  directory.

**Missing from the 25.12 branch (2026-11-04).** Matched by subject against master since
the merge base `8156338`:
- `9b48801` (`__calloc_a` int overflow);
- the 2026-07-08 batch: `e2fa9dc`, `a9ab90b` and `c08a4ab` (uloop UAF), `3362b39` (kvlist
  UAF), `2e0e7f0`, `9d7fb82` and `65f6258` (udebug), plus `329d823`, `dda814a`,
  `72e2b39`, `be161d0` and `17f527f`.

Use subject matching, not only `git cherry`. Patch-id misses some picks:
`68b3f15`/`e1dc23a` share a subject and differ in patch-id.

**`PKG_SOURCE_DATE`.** All 27 Makefile revisions since 2023 (excluding two `2023-12-04.1`
same-day suffixes) use the pin's committer **local** date (`%cs`), including three where UTC
was the day before. The date only reaches the hash through `SUB=libubox-<date with dots>~<sha8>`,
so a wrong date still yields a self-consistent hash. Compare it with `git log -1 --format=%cs <pin>`.

**Hash.** Use the package-Makefile invocation in [[pkg-mirror-hash-reproducible]]: the mirrors
404, the recipe clones git.openwrt.org, and it reproduced the hash in seconds. The rawgit recipe
against the sibling repo gives the same result. Old-pin control: `82f1a830…` for
`libubox-2026.06.19~7dd12784`.

**Host harness (about 1 min).** Steps:
- `git archive <pin> | tar -x`, then configure with
  `cmake -DBUILD_LUA=OFF -DBUILD_EXAMPLES=OFF -DUNIT_TESTING=ON -DCMAKE_C_COMPILER=clang`.
  Host json-c 0.19 is enough.
- `tests/CMakeLists.txt` globs `test-*.c` and builds each test twice, plain and `-san`
  (ASan/UBSan). To show that an upstream regression test fails on the old pin, copy the new
  test file into the old tree.
- shunit2 needs the build dir on `PATH` for `jshn`.
- cram fails 12/13 in the sandbox on every pin, so it is not evidence either way.

OpenWrt never sets `UNIT_TESTING`, so new tests do not affect the package build.

**Consumers.** The `ubus` CLI and `rpcd` call `blobmsg_format_json*` through the shared
`libblobmsg-json`. A `.c`-only fix therefore reaches them with no rebuild.

See also [[uhttpd-bump-checks]], [[rpcd-bump-checks]], [[odhcp6c-bump-checks]],
[[umdns-bump-checks]].
