---
name: riscv64-cross-check-without-toolchain
type: tooling
description: the clone has no riscv64 toolchain and CI never compiles riscv64 code in a package PR, but clang + GNU binutils built from the dl cache (~2 min) + a musl/UAPI header sysroot compiles and links a riscv64 package's libraries at OpenWrt's `-march=rv64gc`; clang emits Zicbop `prefetch.r` for `__builtin_prefetch`, which GNU as rejects
learned: openwrt/openwrt#25581, 2026-10-05
verified: ls /home/hauke/openwrt/openwrt-harness/harness/repos/openwrt/staging_dir | grep -c riscv64 (0 = recipe still needed); grep -A2 'ARCH),riscv64' include/target.mk
---

The clone's `staging_dir` holds only aarch64 toolchains, there is no `qemu-riscv64`, and a
`package/` PR's CI builds only malta/be + x86/64 ([[ci-builds-one-subtarget-per-target]]).
So riscv64-only code (OpenSSL's riscv64 asm, a `CONFIG_ARCH`-keyed recipe) is compiled by
nothing unless you do it yourself. Recipe, all in `$SCRATCHPAD`:

```sh
# GNU as/ld at main's default binutils (toolchain/binutils/Config.version), ~2 min on 16 cores
tar xf $DL/binutils-2.46.1.tar.xz; mkdir b && cd b
../binutils-2.46.1/configure --target=riscv64-openwrt-linux-musl --prefix=$S/rvtc \
  --disable-nls --disable-werror --disable-gdb --disable-gdbserver --disable-sim \
  --disable-libctf --disable-gprofng --without-zstd
make -j16 all-gas all-binutils all-ld && make install-gas install-binutils install-ld
# sysroot: kernel UAPI + musl headers (no libc build needed)
(cd linux-6.18.x && make ARCH=riscv headers_install INSTALL_HDR_PATH=$S/sysroot/usr)
(cd musl-1.2.6 && ./configure --target=riscv64-linux-musl --prefix=/usr \
   CC="clang --target=riscv64-linux-musl" && make install-headers DESTDIR=$S/sysroot)
# stub libc so -shared links (undefined symbols are allowed in a .so)
clang ... -shared -nostdlib -o $S/sysroot/usr/lib/libc.so stub.c; ar rc .../lib{dl,pthread,atomic}.a
# compiler wrapper
clang --target=riscv64-openwrt-linux-musl --sysroot=$S/sysroot -fno-integrated-as \
      -B$S/rvtc/riscv64-openwrt-linux-musl/bin/ -fuse-ld=bfd "$@"
```

Traps:

- `-B$S/rvtc/bin/` (the *prefixed* tool dir) does not work: clang falls back to `/usr/bin/as`
  and dies on `-mabi`. Point `-B` at `<prefix>/<triple>/bin/`, the unprefixed copies.
- clang lowers `__builtin_prefetch` on riscv64 to `prefetch.r` (Zicbop) even at plain
  `rv64gc`, and GNU as rejects it (`extension 'zicbop' required`). `-Wa,-march=...` does not
  override clang's own `-march` for `as`. Stub the macro in the scratch tree instead (OpenSSL:
  `PREFETCH`/`PREFETCH_NEIGHBORHOOD` in `crypto/hashtable/hashtable.c`). GCC does not emit it,
  so this is a recipe artifact, not a finding.
- Two clang builds of the same tree in different directories are not byte-identical (even an
  unchanged `libssl.so.3` differed in 279k bytes), so stripped *size* deltas are meaningful but
  xz deltas carry a few hundred bytes of noise. Use 256 KiB-block xz
  (`--lzma2=preset=9e,lc=0,lp=2,pb=2`) to approximate squashfs.

OpenWrt's riscv64 flags are `-mabi=lp64d -march=rv64gc` (`include/target.mk`, `CPU_TYPE`
generic for every riscv64 target), so an assembler accepting a file at that `-march` is the
real build check. For the in-tree SoCs' extension sets see
[[riscv64-soc-extensions-and-openssl-dispatch]].

See also [[openwrt-cross-gcc-staging-dir-smoke-build]] (the aarch64 equivalent using the
clone's real toolchain).
