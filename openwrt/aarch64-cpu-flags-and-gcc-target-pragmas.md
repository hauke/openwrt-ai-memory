---
name: aarch64-cpu-flags-and-gcc-target-pragmas
type: subsystem
description: only cortex-a53 aarch64 targets get an -mcpu (target.mk defines CPU_CFLAGS for generic + cortex-a53 only; bcm2711/bcm2712/mvebu-cortexa72 build at plain armv8-a), and a GCC `#pragma GCC target ("arch=…")` that is not a superset of the global -mcpu breaks inlining of the fortified memset ("target specific option mismatch") — additive `+feat` is safe; mbedtls sha256/sha512/aesce pragma map
learned: openwrt/openwrt#25579, 2026-10-05
verified: grep -n -A4 'ARCH),aarch64' include/target.mk; grep -A3 'Target: bcm27xx/bcm2712' <clone>/tmp/.targetinfo | grep Optimization
---

**Which -mcpu an aarch64 target really gets.**
[include/target.mk:264](include/target.mk#L264) defines `CPU_CFLAGS_generic = -mcpu=generic` and
`CPU_CFLAGS_cortex-a53 = -mcpu=cortex-a53`, and nothing else for aarch64. `toolchain/gcc/common.mk`
passes `--with-cpu` only for 32-bit ARM, so the aarch64 GCC defaults to plain armv8-a. Result
(clone's `tmp/.targetinfo`, 2026-10-05):

- `-mcpu=cortex-a53`: bcm4908, qualcommbe, airoha an7581/an7583, bcm27xx/bcm2710, microchipsw,
  imx/cortexa53, qualcommax, mediatek mt7622/filogic, sunxi/cortexa53, mvebu/cortexa53
- `-mcpu=generic`: armsr/armv8, layerscape/armv8_64b, rockchip/armv8
- **no -mcpu at all** (`Target-Optimization: -Os -pipe`): bcm27xx/bcm2711 and mvebu/cortexa72
  (`CPU_TYPE:=cortex-a72`), bcm27xx/bcm2712 (`cortex-a76`). target.mk prints a "doesn't
  correspond to a known type" warning for them.

So "breaks with -mcpu=cortex-a76" is never an in-tree default build. It is reachable only through the user's
"Target Optimizations" string ([toolchain/Config.in:10](toolchain/Config.in#L10), behind `TARGET_OPTIONS`) or a
future target.mk change. Say that, and show the before/after, before calling it a regression.

**The GCC inlining rule.** `aarch64_can_inline_p` requires the callee's ISA flags to be a
subset of the caller's, and that applies to `always_inline` functions too. The fortified `memset` (musl
`fortify-headers`, `include/fortify` in the toolchain) is declared with the global `-mcpu` ISA
before a file's `#pragma GCC target`. Any function after an **`arch=`** pragma that drops a
feature of the global target (CRC for cortex-a53/a72, F16/RCPC/DOTPROD/SSBS for a55/a76/neoverse-n1)
then fails with `inlining failed in call to 'always_inline' 'memset': target specific
option mismatch`. An **additive** pragma (`"+crypto"`, `"+sha3"`) cannot drop anything, and
GCC 13.3/14.4/15.1 `arm_neon.h` wraps the crypto intrinsics in `+nothing+sha2`/`+nothing+sha3`/`+nothing+aes`,
so additive pragmas also inline the intrinsics on every GCC version main offers.

**mbedtls 3.6.7 pragma map** (all regions start after `<string.h>` and cover `*_init()`'s memset):
- `library/aesce.c:99`: `+crypto`, which is safe. `MBEDTLS_AESCE_C` is already on in OpenWrt's config, so
  runtime HWCAP-gated AES-CE already ships.
- `library/sha256.c:~105`: `arch=armv8-a+crypto`. It breaks for `cortex-a53`/`a72`. OpenWrt's patch 103 from #25579
  (upstream Mbed-TLS/mbedtls#10986, open as of 2026-10-05) makes it `+crypto` on AArch64.
- `library/sha512.c:94`: `arch=armv8.2-a+sha3`. It is fine for a53/a72/generic and breaks for a55/a76/neoverse-n1.
  `+sha3` fixes it (compiled clean at 7 `-mcpu` values on GCC 14.4).
- TF-PSA-Crypto v1.1.1 (mbedtls 4.1.x) has the same two pragmas at `drivers/builtin/src/sha256.c:105`
  and `sha512.c:94`, so an mbedtls 4.x update must carry the sha256 fix along.

**How to settle a "does the new arch code leak" question.** `objdump -d` per function,
grepping the new mnemonics (`sha256h`, `sha512h`, `aese`, LSE, `sqrdmlah`, `[su]dot`). Then md5 each
non-crypto function's disassembly with the option off and on. For mbedtls only
`*_process_many_a64_crypto` changed, and `init`/`clone`/`starts`/`finish` were identical even inside
the `arch=armv8.2-a` region.

Compile with the clone's toolchain per [[openwrt-cross-gcc-staging-dir-smoke-build]], with the exact flags
from the package's `build.ninja` in `build_dir` (mbedtls adds its own `-Werror -O2`). Run the result with
[[aarch64-userspace-qemu-system-test-harness]]. Package CI never compiles aarch64
([[ci-builds-one-subtarget-per-target]]).
