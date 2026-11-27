---
name: mdnsd-build-recipe
type: tooling
description: How to build mdnsd in the sandbox: cross-compile against the OpenWrt aarch64 musl staging dir, per-commit loop, host gcc/clang compile-only check
learned: openwrt/mdnsd#37, 2026-10-04
verified: ls <repos>/openwrt/staging_dir/target-aarch64_cortex-a53_musl/usr/lib | grep -E 'ubox|ubus|udebug|json'
---

mdnsd needs libubox, libubus, libblobmsg_json, json-c and libudebug (see
`CMakeLists.txt`). None of them is installed on the host, but the read-only
OpenWrt build tree has them: `staging_dir/target-aarch64_cortex-a53_musl`
(also `target-aarch64_generic_musl`; `target-aarch64_cortex-a76_musl` has
no libubox/ubus) with `toolchain-aarch64_cortex-a53_gcc-14.4.0_musl`. The
staging tree can change between runs, so re-check it with `ls` first.

**Cross build (what OpenWrt ships).** Build out-of-tree in `$SCRATCHPAD`,
never in the checkout:

```sh
S=<repos>/openwrt/staging_dir
T=$S/target-aarch64_cortex-a53_musl
TC=$S/toolchain-aarch64_cortex-a53_gcc-14.4.0_musl
export STAGING_DIR=$T   # without it the driver warns "STAGING_DIR not defined"
cmake -S <checkout> -B "$SCRATCHPAD/build" \
  -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
  -DCMAKE_C_COMPILER=$TC/bin/aarch64-openwrt-linux-musl-gcc \
  -DCMAKE_FIND_ROOT_PATH="$T/usr;$TC" \
  -DCMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER \
  -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY \
  -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY \
  -DCMAKE_C_FLAGS="-I$T/usr/include" \
  -DCMAKE_EXE_LINKER_FLAGS="-L$T/usr/lib -Wl,-rpath-link=$T/usr/lib"
cmake --build "$SCRATCHPAD/build" -j8
```

The project's own `-Wall -Werror` applies. Check that
`grep -E '^(ubox|ubus|udebug|json):' build/CMakeCache.txt` points into `$T`.
A build takes seconds.

**Bisectability.** Loop over `git rev-list --reverse upstream/master..HEAD`.
For each commit, run `git archive $c | tar x -C "$SCRATCHPAD/src-$c"` and the
cmake commands above. Do not check commits out in the shared worktree.

**Newer compilers, without linking.** Host gcc 16 and clang 23 can compile
(`-c`, not link) the eight sources against the staging headers:
`$cc -c -Os -ggdb -Wall -Werror --std=gnu99 -Wmissing-declarations -idirafter $T/usr/include`.
Use `-idirafter`, not `-I`: `$T/usr/include` holds unrelated package headers
(`fts.h`, `md5.h`, …) that must not shadow the host libc. This catches new
compiler warnings (cf. `dbee550`, a gcc-15 fix) without host builds of the
libraries.

**Host sanitizer build (`UNIT_TESTING`, clang ASan/UBSan, libFuzzer).** This
needs libubox, ubus and libudebug built for the host. Export each sibling
checkout with `git archive HEAD | tar x` into `$SCRATCHPAD/dep-<repo>` and
install into `P=$SCRATCHPAD/prefix`. The host has json-c; it has no libc++.

```sh
# libubox
cmake -S . -B build -G Ninja -DCMAKE_INSTALL_PREFIX=$P -DBUILD_LUA=OFF \
  -DBUILD_EXAMPLES=OFF -DUNIT_TESTING=OFF && cmake --build build && cmake --install build
# ubus: same, plus -DCMAKE_PREFIX_PATH=$P -DCMAKE_C_FLAGS=-I$P/include
#       -DCMAKE_{EXE,SHARED}_LINKER_FLAGS="-L$P/lib -Wl,-rpath,$P/lib"
# udebug: its CMake requires ucode headers even for libudebug, so stub the dir
cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH=$P -Ducode_include_dir=$P/include \
  -DCMAKE_C_FLAGS=-I$P/include -DCMAKE_SHARED_LINKER_FLAGS="-L$P/lib -Wl,-rpath,$P/lib"
cmake --build build --target udebug && cp build/libudebug.so $P/lib && cp udebug*.h $P/include
# mdnsd
cmake -S <src> -B <bld> -G Ninja -DCMAKE_C_COMPILER=clang -DUNIT_TESTING=ON \
  -DCMAKE_PREFIX_PATH=$P -DCMAKE_EXE_LINKER_FLAGS="-Wl,-rpath,$P/lib"
cmake --build <bld> --target dhpf-san     # <bld>/tests/dhpf-san <packet-file>
```

Pitfalls:
- **The test tools did not compile on master as of 2026-10-04.**
  `dns.h` uses `bool` without `<stdbool.h>` (since `ca9b8765aea3`). The tests
  also do not link: `umdns_udebug_printf()` and `umdns_udebug_config()` live in
  `main.c` (since `b1e023eda358`), which the tests replace with their own
  `main()`. Check with `grep -n stdbool dns.h; grep -n umdns_udebug tests/*.c tests/fuzz/*.c`.
  If both are still missing, add the include and stubs next to the existing
  `cfg_proto` stubs.
- **`tests/fuzz` links with `-stdlib=libc++`**, which this host lacks. To
  verify locally, re-run CMake's own link command without it:
  `cmd=$(ninja -C <bld> -t commands tests/fuzz/test-fuzz | tail -1 | sed 's/ -stdlib=libc++//'); (cd <bld> && eval "$cmd")`.
- **libFuzzer writes `crash-*` artifacts into the current directory.** Run it
  from `$SCRATCHPAD`, never from the checkout. `test-fuzz -runs=0 <dir>` replays
  a corpus without fuzzing.
- **The CTest entry fuzzes for 300 s** with `${CMAKE_CURRENT_SOURCE_DIR}/corpus`
  as its first corpus directory, so libFuzzer adds new inputs to the tracked
  `tests/fuzz/corpus/`. Run it on a scratch copy of the corpus.
- **Symbolizing frames:** there is no `llvm-symbolizer` on the host. Use
  `addr2line -f -i -e <binary> <offset>` with the `+0x…` offsets from the
  ASan report.
- **Record the exit code immediately** when looping over inputs. In
  `echo "$(basename $f) rc=$?"` the `$(…)` runs first and resets `$?`, so a
  missing or crashing binary prints `rc=0`. Use `cmd; rc=$?` and print
  `$rc` afterwards.
- **`$SCRATCHPAD` does not survive between review rounds.** The host prefix
  (libubox/ubus/udebug) has to be rebuilt each round, which takes about a
  minute.

See also [[mdnsd-review-tooling]].
