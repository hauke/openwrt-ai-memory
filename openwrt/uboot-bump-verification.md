---
name: uboot-bump-verification
type: tooling
description: A `uboot-<vendor>` version bump is settled offline-ish in ~10 min — PKG_HASH via the GitLab release `.sig` (Tom Rini's ed25519 key; ftp.denx.de stops at 2026.07), byte-exact refresh via `diff -up`, a full-line defconfig sweep over every UBOOT_TARGETS config, and a real aarch64 cross-build with the clone's toolchain; CI builds no uboot-* package; the 2025.10 `SYS_`→`ENV_RELOC_GD_ENV_ADDR` rename is still stale in some OpenWrt-local defconfigs
learned: openwrt/openwrt#24533 (uboot-mvebu 2026.04 -> 2026.10), 2026-10-13
verified: gpg --verify u-boot-2026.10.tar.bz2.sig /home/hauke/openwrt/dl/u-boot-2026.10.tar.bz2   # Good signature, key F3CEA8743D60E0192F9B4C7A2BE2A0F50ABFE40A
---

**1. `PKG_HASH`.** U-Boot releases are signed by Tom Rini, using ed25519 key
`F3CEA8743D60E0192F9B4C7A2BE2A0F50ABFE40A`. The same key signed 2026.04 and 2026.10.

- Where the signature lives:
  - From 2026.10 on, the `.sig` is only in the GitLab release:
    `https://git.u-boot-project.org/u-boot/u-boot/-/releases/v<ver>/downloads/u-boot-<ver>.tar.bz2.sig`.
    The release JSON is at `…/api/v4/projects/u-boot%2Fu-boot/releases/v<ver>`.
  - `ftp.denx.de/pub/u-boot/` still lists 2026.07 and older with `.sig`, but 2026.10 returns 404.
- Where to get the key:
  - `keys.openpgp.org/vks/v1/by-fingerprint/<fpr>` works.
  - keyserver.ubuntu.com returned 404 for a fingerprint search, but a search by
    `trini@konsulko.com` works.
- The signature covers the `.tar.bz2` itself, so verify it directly against the dl-cache file. This
  avoids the circularity of hashing a cache file that was fetched with the Makefile under review.

**2. Tarball layout.** From 2026.10 the top-level directory is `u-boot-v<ver>/`. On main this is
handled by `include/u-boot.mk:16` (7782eaada2, 2026-10-10). A bump PR based on an older main would
fail to unpack, so check with `git merge-base --is-ancestor 7782eaada2 HEAD`.

**3. Refresh.** Apply each patch to the vanilla tarball with `patch -F0` (no fuzz or offset lines).
Then regenerate it with `diff -up --label a/<f> --label b/<f>`, using `--label /dev/null` for new
files, and copy the patch header through. A byte-identical result is exactly what
`make package/<p>/refresh` produces. See [[quilt-refresh-hunk-header-context]].

**4. Defconfig sweep over every variant.** `UBOOT_CONFIG` defaults to the `U-Boot/<name>` target
name (`include/u-boot.mk`). For each one, run `make O=<dir> <cfg>_defconfig`, then check that every
non-comment line of `configs/<cfg>_defconfig` appears verbatim in `.config`. Do this on both the old
and new version. A line missing only on the old version is a fix; a line missing on the new version
is a regression. Also `diff` the sorted `.config` files between versions to spot upstream default
flips: `NET_LEGACY=y` is new in 2026.10, and `LMB_ARCH_MEM_MAP` is now `default y if ARMADA_8K`.
The mechanics are in [[uboot-defconfig-verify-without-toolchain]].

**5. Real cross-build (aarch64).** The clone's
`staging_dir/toolchain-aarch64_generic_gcc-14.4.0_musl` builds U-Boot. GCC 14 is main's default
(`toolchain/gcc/Config.in`).

```sh
export STAGING_DIR=<clone>/staging_dir PATH=<that toolchain>/bin:$PATH
make O=$o olddefconfig && make O=$o CROSS_COMPILE=aarch64-openwrt-linux-musl- -j16
```

- **Time:** about 1 min per board, and 10 builds (5 boards × old/new) fit in roughly 6 minutes.
- **Coverage gap:** there is no arm32 or MIPS toolchain in the clone, so armv7 variants (mvebu
  omnia, clearfog, helios4) and ath79 cannot be built.
- **Why the build matters:** CI's core-packages job builds only malta/be and x86/64, so a green PR
  never compiled any `uboot-*` variant. See [[ci-builds-one-subtarget-per-target]].
- **Apply `UBOOT_CUSTOMIZE_CONFIG` before building:** use `scripts/config --file .config …` and then
  `olddefconfig`.

**6. The `SYS_RELOC_GD_ENV_ADDR` rename is a class of bug.**
- **What changed:** upstream 123682c7651d renamed it to `ENV_RELOC_GD_ENV_ADDR`. 2025.07 still has
  `SYS_`; 2025.10 and later have only `ENV_`.
- **Why it hides:** upstream renamed every in-tree defconfig, but OpenWrt-local board defconfigs
  added by patches kept the old name, which Kconfig drops without any message.
  - mvebu RB5009 was fixed by #24533.
  - As of 2026-10-13, main still carries `CONFIG_SYS_RELOC_GD_ENV_ADDR=y` in `uboot-airoha`
    400/401/402 (2026.07) and `uboot-ath79` 400/401 (2026.04), where it is dead.
  - `uboot-d1` (2024.01) and `uboot-kirkwood` (2020.04) legitimately keep the old name.
- **openwrt-25.12:** it pins mvebu at 2025.10, so the RB5009 U-Boot there is built without the
  option.
- **Sweep:**

  ```sh
  git grep -n SYS_RELOC_GD_ENV_ADDR <rev> -- package/boot
  ```

  Cross-check each hit with `PKG_VERSION`: 2025.10 or newer means the line is dead.
