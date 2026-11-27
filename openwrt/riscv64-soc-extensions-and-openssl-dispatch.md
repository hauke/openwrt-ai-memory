---
name: riscv64-soc-extensions-and-openssl-dispatch
type: subsystem
description: which ISA extensions OpenWrt's riscv64 SoCs advertise (only siflower sf21 has Zbc, none has standard V; D1's xtheadvector is never reported as V), and how OpenSSL's riscv64 asm dispatches — hwprobe needs musl >= 1.2.6 (main yes, 25.12's 1.2.5 no), extension code is `.word`-encoded, base AES asm runs unconditionally
learned: openwrt/openwrt#25581, 2026-10-05
verified: grep -A1 'riscv,isa-extensions' target/linux/siflower/dts/sf21.dtsi; git show upstream/openwrt-25.12:toolchain/musl/common.mk | grep PKG_VERSION
---

**In-tree riscv64 hardware (2026-10, kernel 6.18 DTS):**

| target | SoC / core | Zb* | Zbc | V |
|---|---|---|---|---|
| d1 | Allwinner D1, C906 | — | — | `xtheadvector` only |
| sifiveu | FU540 / FU740 | — | — | — |
| starfive | JH7100 | — | — | — |
| starfive | JH7110 (U74) | Zba, Zbb | — | — |
| siflower/sf21 | SF21 (BPI-RV2) | Zba, Zbb, Zbs | **yes** | — |

(`target/linux/siflower/dts/sf21.dtsi`; the others are upstream DTS in linux.git. Note that
jh7110/fu740 list the S7/E51 monitor core first, so `grep -m1` shows the wrong core.) Linux
6.18 `sys_hwprobe.c:86` sets `RISCV_HWPROBE_IMA_V` only for *standard* V
(`riscv_isa_extension_available(NULL, v)`), so the D1's XTheadVector 0.7.1 can never be
mistaken for RVV 1.0 by userspace that probes properly.

**OpenSSL riscv64 asm (`asm_arch => 'riscv64'`, 3.5.8 = 3.5.9 byte-identical):**

- Runtime detection (`crypto/riscvcap.c`) uses `riscv_hwprobe` + `getauxval(AT_HWCAP)` only
  when `include/crypto/riscv_arch.h` sees `<asm/hwprobe.h>` **and** `__NR_riscv_hwprobe`.
  musl 1.2.6 (main) defines it, musl 1.2.5 (`openwrt-25.12`) does not. On 25.12 the
  extension paths would therefore never be selected unless `OPENSSL_riscvcap` is set in the
  environment. A set `OPENSSL_riscvcap` replaces hwprobe entirely.
- Every extension instruction in the perlasm output is `.word`-encoded, and no file uses
  `.option arch`. The asm assembles at `-march=rv64gc` with any binutils, so "needs a newer
  assembler" is not a valid concern.
- These run on every riscv64 CPU regardless of extensions: `aes-riscv64.s` (base-ISA
  T-table AES; `$AESASM_riscv64` omits `aes_core.c`; its `.word`s are the `.rodata` tables)
  and `riscv64cpuid.s` (`CRYPTO_memcmp`, `OPENSSL_cleanse`).
- Everything else is gated:
  - GHASH: Zbc (+Zbkb or Zbb variants), or Zvkg / Zvkb+Zvbc.
  - ChaCha20: V + Zbb.
  - AES: Zkn or Zvkned.
  - SHA-2: Zvknh* + Zvkb.
  - SM3/SM4: Zvksh/Zvksed, built only with `OPENSSL_WITH_SM234`.
  - All vector paths also require `riscv_vlen() >= 128`.
- So on in-tree boards only sf21 reaches an extension path (Zbc GHASH). For d1, sifiveu and
  starfive the asm switch only means the base AES/memcmp/cleanse asm.

Until #25581 (open as of 2026-10-05) `linux-riscv64-openwrt` inherited `linux-generic64`,
which has no `asm_arch`. Configure then reports `"asm" => "no asm_arch"`, and the riscv64
build was C-only despite `OPENSSL_WITH_ASM=y`. Check `110-openwrt_targets.patch` before
assuming either state.

See also [[riscv64-cross-check-without-toolchain]],
[[openssl-local-patch-010-aead-empty]].
