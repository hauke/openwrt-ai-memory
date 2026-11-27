---
name: uboot-defconfig-verify-without-toolchain
type: tooling
description: A uboot-<vendor> board patch is fully checkable with host tools only — unpack the pinned tarball from the dl cache, apply the whole patch series, run `make <board>_defconfig` — and an unknown Kconfig symbol in a defconfig is silently dropped, so a "missing symbol" never breaks the build
learned: openwrt/openwrt#24600, 2026-08-22 (recurred on #24548; maintainer ruling added 2026-08-23)
verified: cd $SCRATCHPAD/u-boot-<ver> && make <board>_defconfig   # needs only gcc/bison/flex, no cross compiler
---

`make <board>_defconfig` is a **host** build — `scripts/kconfig/conf` plus bison and
flex. No cross toolchain is involved, so a new `configs/<board>_defconfig` added by a
`package/boot/uboot-*/patches/` patch can be validated end to end in about two minutes.
CORRECTED (#24533, 2026-10-13): aarch64 U-Boot variants *can* be cross-compiled here, using the
clone's `staging_dir/toolchain-aarch64_*` (about 1 min per board; recipe in
[[uboot-bump-verification]]). There is still no arm32 or MIPS toolchain. This matters because
OpenWrt CI does not build boot packages for a PR (see
[[ci-builds-one-subtarget-per-target]]), so a green run says nothing about a U-Boot patch.

```sh
tar xf /home/hauke/openwrt/dl/u-boot-2025.10.tar.bz2 -C "$SCRATCHPAD"
cd "$SCRATCHPAD/u-boot-2025.10"
for p in <openwrt>/package/boot/uboot-mediatek/patches/*.patch; do
    patch -p1 -sN --fuzz=3 -i "$p" >/dev/null 2>&1 || echo "FAILED: $(basename "$p")"
done
make <board>_defconfig
# then: did every requested line actually survive?
while IFS= read -r l; do
    case "$l" in \#*|"") continue;; esac
    grep -qxF "$l" .config || echo "NOT APPLIED: $l"
done < configs/<board>_defconfig
```

(This loop also flags `CONFIG_X=n` lines, which Kconfig writes as `# CONFIG_X is not set`. Treat
that form as applied.)

The `PKG_VERSION` in the package Makefile names the tarball, and the dl cache has the
release tarballs (`u-boot-2013.10` … `u-boot-2026.07`). On #24600 the full 131-patch
25.12 `uboot-mediatek` series applied to 2025.10 with **0** failures — a boot-package
series is far more likely to apply cleanly than a kernel series, so a failure there is
worth investigating rather than shrugging at.

**The load-bearing fact: an unresolvable symbol in a defconfig is a silent no-op.**
Kconfig drops `CONFIG_FOO=y` for a symbol no `Kconfig` file declares, with no warning
and no error, and everything else in the file still applies. So "this backport's
defconfig references `CONFIG_RNG_MTK_V2`, which the release branch's patch set does not
provide" is never a build break — the real consequence is whatever the *resolvable*
neighbours then enable (there, `CONFIG_CMD_RNG`/`CONFIG_DM_RNG` are generic upstream
symbols that exist, so the board would ship an `rng` command with no driver behind it).
State that consequence, not "the build will fail".

**The RNG case is a class, not a one-off, and it is the branch gap that causes it.**
`openwrt-25.12` pins U-Boot **2025.10** with a 131-patch `uboot-mediatek` series that
stops at `160-…`; `main` pins **2026.07** and carries `180-…195-` — the mtk TRNG driver
(`181-rng-mtk-rng-v2-…`) and the per-SoC `rng` nodes (`193-mediatek-mt7981-add-RNG-node`).
Any filogic board defconfig written against `main` that sets `CONFIG_RNG_MTK_V2=y`
therefore loses exactly that one line on 25.12 while `CONFIG_DM_RNG=y`/`CONFIG_CMD_RNG=y`
survive. #24548 (netis N6 V2) hit it again, and its patch was the *only* one in the whole
25.12 series to mention RNG — a one-line `grep -rl RNG_MTK_V2 package/boot/uboot-mediatek/patches/`
tells you which branch you are on.

**Hauke's ruling on the RNG case (openwrt#24548, 2026-08-22): drop the options, do not
keep the pick verbatim.** I had reported the dropped symbol as harmless and recommended
leaving the three lines alone, on the grounds that a backport should match `main`. That
is not the call the maintainer makes. His inline comment was *"Please drop
`CONFIG_RNG_MTK_V2`. The driver is not available in OpenWrt 25.12. Drop all the
`CONFIG_*RNG*:` options they are not needed. Mention this change in the commit message,
see cf51ed878410 / #24600"* — so the expected shape for any backported
`uboot-mediatek` board patch carrying RNG config is:

- remove `CONFIG_DM_RNG` / `CONFIG_RNG_MTK_V2` / `CONFIG_CMD_RNG` from the defconfig **and
  fix the hunk's added-line count** (`@@ -0,0 +1,111 @@` → `108`; a wrong count makes the
  patch fail to apply, and nothing in CI compiles a boot package to catch it), and
- add a bracket note after the cherry-pick trailer, above the author's `Signed-off-by`.
  `cf51ed878410` is the reference and its wording is reused verbatim:
  `[ drop CONFIG_CMD_RNG/CONFIG_DM_RNG/CONFIG_RNG_MTK_V2: no mtk-rng`
  `  driver in the 25.12 uboot-mediatek patch set ]`

So recommend the drop, in this form, rather than presenting it as a judgement call. The
general lesson generalises past RNG: for a *config* symbol the release branch cannot
resolve, "matches upstream verbatim" loses to "the defconfig should describe what this
branch actually builds". See [[backport-trailer-names-merged-main-sha]] for the trailer
shapes the branch accepts.

Two more data points from the same run, both on 2025.10 with the 25.12 series applied:
`ubi detach` **does** exist (`cmd/ubi.c`, from `100-23-cmd-ubi-make-volume-find-create-remove-APIs-public.patch`
and friends), so a defenv that works around the busy-volume `ubi remove` bug with
`ubi detach ; ubi part ubi ;` works on the release branch too; and the board DTS compiles
with

```sh
cd arch/arm/dts && cpp -nostdinc -x assembler-with-cpp -undef -D__DTS__ \
    -I. -I../../../include -I../../../dts/upstream/include -o out.pre <board>.dts
```

The symbol-existence question on its own is one grep, after the series is applied:

```sh
grep -rhoP '^\s*(menu)?config\s+\K[A-Z0-9_]+' $(find . -name 'Kconfig*') | sort -u > syms
grep -oP '^CONFIG_\K[A-Z0-9_]+(?==)' configs/<board>_defconfig |
    while read s; do grep -qx "$s" syms || echo "MISSING: CONFIG_$s"; done
```

Two gotchas for the U-Boot board DTS in the same patch (`arch/arm/dts/<board>.dts`,
compilable with `cpp` + `dtc` exactly as in [[dts-compile-headers-only]]):

- U-Boot keeps its dt-bindings headers in **`dts/upstream/include`**, not `include/`.
  Without `-I dts/upstream/include` the `cpp` pass dies on
  `dt-bindings/interrupt-controller/irq.h`.
- mediatek boards need **no `arch/arm/dts/Makefile` entry**; `CONFIG_DEFAULT_DEVICE_TREE`
  alone drives the build, so a patch that does not touch that Makefile is not incomplete.
