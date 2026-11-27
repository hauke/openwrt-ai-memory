---
name: aarch64-userspace-qemu-system-test-harness
type: tooling
description: there is no qemu-user in the sandbox, but the clone's armsr/armv8 kernel Image boots under qemu-system-aarch64 -M virt with an initramfs of static musl binaries and a tiny C /init, so aarch64 userspace (e.g. mbedtls test suites) runs end to end in ~3 min per CPU model; -cpu cortex-a53 = SHA2 without SHA512, -cpu max = both, and no model lacks crypto
learned: openwrt/openwrt#25579, 2026-10-05
verified: ls <clone>/build_dir/target-aarch64_generic_musl/linux-armsr_armv8/linux-*/arch/arm64/boot/Image; which qemu-aarch64 (absent) qemu-system-aarch64 (present)
---

`qemu-aarch64`/`qemu-aarch64-static` are not installed. `qemu-system-aarch64` is, and the clone
has a built armsr kernel at
`build_dir/target-aarch64_generic_musl/linux-armsr_armv8/linux-6.18.44/arch/arm64/boot/Image`
(as of 2026-10-05). It has `BLK_DEV_INITRD=y` and PL011 console, but **no `RD_GZIP`**, so the cpio
must be uncompressed.

Recipe, all in `$SCRATCHPAD`:

1. Cross-build static binaries with the clone's `toolchain-aarch64_cortex-a53_gcc-14.4.0_musl`
   (`export STAGING_DIR=<clone>/staging_dir/target-aarch64_cortex-a53_musl`, `-static`). For a CMake
   package, use a 5-line toolchain file (`CMAKE_SYSTEM_NAME Linux`, `CMAKE_C_COMPILER`, `CMAKE_FIND_ROOT_PATH`).
2. `/init` is a ~40-line static C program. It `mknod`s `/dev/urandom` (1,9), `/dev/random` (1,8) and `/dev/null` (1,3),
   `fork`/`execv`s each test and prints `exit=`, prints `getauxval(AT_HWCAP)`, then `sync(); reboot(RB_POWER_OFF)`.
3. `(cd rootfs && find . | cpio -o -H newc) > r.cpio`
4. `qemu-system-aarch64 -M virt -cpu cortex-a53 -smp 2 -m 1024 -nographic -no-reboot -kernel Image -initrd r.cpio -append "console=ttyAMA0 rdinit=/init quiet"`.
   Run the CPU models in parallel (`&` + `wait`) and redirect each to a log.

CPU models:
- `-cpu cortex-a53` gives HWCAP `0x8ff` (AES/SHA1/SHA2, no SHA512).
- `-cpu max` gives `0x1fffffffff` (SHA512, SHA3, …).
- No QEMU aarch64 model lacks the crypto extensions, so a C-fallback path ("CPU without SHA2") cannot be
  exercised this way. Rely on the author's hardware (e.g. RPi4/BCM2711) for that.

TCG timing is meaningless: mbedtls SHA-256 measured 98 MB/s on the hardware path and 87 MB/s on C. Use the run for
correctness, not speed.

mbedtls specifics (3.6.7):
- Build with `-DENABLE_TESTING=ON -DENABLE_PROGRAMS=ON` from a tree **without patch 101**, because 101 removes
  `programs/test` (`selftest`, `benchmark`) and `ssl_client2` then fails CMake generate.
- Builds take ~6 s with ninja.
- Suites open `../framework/data_files/…` relative to cwd, so copy `framework/data_files` to `/framework`
  and run from `/t`.
- Without `/dev/urandom`, `psa_crypto_init()` returns -148 (`PSA_ERROR_INSUFFICIENT_ENTROPY`) and
  `psa_crypto_hash`/`ctr_drbg`/`entropy` fail spuriously.

wolfssl specifics (5.9.4, openwrt/openwrt#25440, 2026-10-08):
- Libtool drops a plain `-static` from `LDFLAGS` for programs. After the normal build, `rm` the binary and
  relink with `make LDFLAGS="-all-static -flto=auto -fuse-linker-plugin" wolfcrypt/test/testwolfcrypt`.
- `configure` generates `wolfcrypt/test/test_paths.h` with an **absolute** `CERT_PREFIX` and
  `CERT_WRITE_TEMP_DIR` (`@abs_top_srcdir@/`). A guest without that path fails "can't open clientKey …
  errno=2" (RSA NOPAD). With `USE_CERT_BUFFERS_*` it fails at the RSA key write instead, and a `-DCERT_PREFIX`
  override is ignored. What worked: copy `certs/` into the cpio at the same absolute build path. The header
  also honours `-DCERT_REL_PREFIX='"./"'`; that is untried here.
- With that, 5.9.4 passes 67/67 tests and 5.9.2 63/63 on both `cortex-a53` and `max`, ~1 min per model.

See also [[aarch64-cpu-flags-and-gcc-target-pragmas]], [[openwrt-cross-gcc-staging-dir-smoke-build]],
[[sandbox-netns-veth-daemon-testing]].
