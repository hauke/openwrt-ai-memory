---
name: kselftests-bpf-flag-plumbing
type: subsystem
description: CORRECTED: `kselftests-bpf` flag paths on 6.6/6.12/6.18 — env `EXTRA_CFLAGS` reaches kbuild's `Makefile.modfinal` (.mod.o → ARM hard-float mismatch); `SAN_CFLAGS` fixes target userspace but its default `SAN_LDFLAGS ?= $(SAN_CFLAGS)` rides OpenWrt's exported `LDFLAGS=` into the HOST libbpf.so link, so `bpf_testmod.ko` fails on every internal-toolchain target (`-fhonour-copts`); CI never builds the package
learned: openwrt/openwrt#25535 (25.12 backport of 8694449c7a90), 2026-10-04; CORRECTED on #25536 (24.10 backport), 2026-10-22
verified: out/openwrt/kselftests-bpf-hostchain.sh v6.6.157 openwrt-24.10 hack-6.6   # old rc=0, new rc=2 at host libbpf.so link; same for v6.12.112/openwrt-25.12/hack-6.12 and v6.18.55/main/hack-6.18
---

`Build/Compile` puts `MAKE_VARS` in front of `$(MAKE)`, so they are **environment**
variables. Make lets a command-line assignment, or a `:=` in a makefile, override them.
OpenWrt also runs every package build with `CFLAGS=` and `LDFLAGS=` exported
(`include/toplevel.mk:45-46`). GNU make therefore re-exports the selftests' own
`CFLAGS +=`/`LDFLAGS +=` into **every** sub-make, host ones included. That decides
where each flag lands. Identical on v6.6.157, v6.12.108/.112 and v6.18.55 except where
noted:

- **Env `EXTRA_CFLAGS` (the pre-`8694449c7a90` form).** `scripts/Makefile.build:24`
  resets it, but `scripts/Makefile.modfinal:13` includes `Makefile.lib` without that
  reset, and `Makefile.lib:4` has `ccflags-y += $(EXTRA_CFLAGS)`. So `bpf_testmod.mod.o`
  (plus `.module-common.o` on 6.12) gets the target userspace flags. On hard-float ARM32
  that puts `-mfloat-abi=hard` against the kernel's `-msoft-float`. This was confirmed
  empirically on 6.6.157 with an external module: the env var lands in `.t.mod.o.cmd`
  and not in `.t.o.cmd`. It never reached target libbpf or `test_verifier`: 0 of 5
  compile lines and 0 of 19 libbpf objects carried `-mcpu=`. On 6.6 and 6.12 the host
  chain still built. On 6.18 kbuild removed `EXTRA_*FLAGS` (`e966ad0edd00`), and the
  host libbpf rule passes `EXTRA_CFLAGS='-g $(OPT_FLAGS) $(EXTRA_CFLAGS)'`, which makes
  32 host compile errors.
- **`SAN_CFLAGS` (the merged form on main, 25.12 `60827c1dc2`, and 24.10 #25536).** The
  compile side is right. Kbuild never reads it (`git grep -w` over `scripts Makefile arch`
  is empty). It reaches selftests `CFLAGS` and the target libbpf/runqslower
  `EXTRA_CFLAGS`, so 5 of 5 and 19 of 19 compile lines carry the flags. Host
  libbpf/libsubcmd/resolve_btfids reset `CFLAGS` with `:=` or use `HOSTCFLAGS`.
  **The link side is broken.** `SAN_LDFLAGS ?= $(SAN_CFLAGS)` (6.6 line 29) feeds
  `LDFLAGS += $(SAN_LDFLAGS)` (line 33), and the exported `LDFLAGS` reaches the
  `$(HOST_BPFOBJ)` sub-make, which overrides `EXTRA_CFLAGS`/`CC` but not `LDFLAGS`.
  libbpf's `libbpf.so` rule (6.6 `Makefile:166`) runs `$(CC) $(CFLAGS) $(LDFLAGS)`
  with `CC=$(HOSTCC)`, and host gcc dies on `-fhonour-copts` (`rules.mk`, every
  internal-toolchain build). `bpf_testmod.ko` → `$(RESOLVE_BTFIDS)` → `$(HOST_BPFOBJ)`,
  so the package fails. Controls: the old form passes, and the new form with `LDFLAGS`
  *unset* passes, so the `toplevel.mk` export is the trigger.
  **Tested remedy:** add `SAN_LDFLAGS=` to `MAKE_VARS`. An env-defined empty value
  defeats the `?=`. Target links still get `LDLIBS="$(TARGET_LDFLAGS)"`. The host chain
  and `test_verifier` then build on all three kernels. Check whether a follow-up landed
  before re-raising this.
- **Expected noise:** `cc: error: unrecognized command-line option '-fhonour-copts'` comes
  from the `LP64` `$(shell)` probe in `tools/scripts/Makefile.arch:41`, once per sub-make
  that includes it (target libbpf, host libbpf, resolve_btfids). It is not a failure.
  `libbpf.pc` `LIBDIR` is identical with and without it. Count only `Error 1`/rc.
- **`TOOLCHAIN_INCLUDE` is dead.** Nothing in v6.6.157 or v6.12.108 `tools/` reads it.
- **CI blind spot:** the package depends on `@KERNEL_DEBUG_INFO_BTF`, which has no
  default, so the core-packages job (`CONFIG_ALL=y`) never selects it. A green run, and an
  automated "no issues", is no evidence about this package.
- **How to test:** a `test_verifier`-only smoke build (~5 s, recipe in
  [[openwrt-cross-gcc-staging-dir-smoke-build]]) is **not enough**. It never builds the
  host chain, which is exactly how #25535's review missed the link failure. Always also
  build the bare `bpf_testmod.ko` goal, or `$(OUTPUT)/tools/build/host/resolve_btfids/resolve_btfids`,
  with `CFLAGS= LDFLAGS=` exported (`out/openwrt/kselftests-bpf-hostchain.sh`). It is
  host-only, takes about 20 s per kernel, and stops before kbuild. Sources come from
  `git archive <tag> tools scripts include kernel/bpf Makefile arch/{arm64,x86}/include`
  plus `hack-<X.Y>/200-tools_portability.patch`. 24.10 builds `bpf_testmod.ko` on 6.6
  too (`kernel_patchver_ge,6.4`).

See also [[ci-builds-one-subtarget-per-target]].
