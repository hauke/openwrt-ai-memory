---
name: dts-dir-move-not-on-25-12
type: convention
description: ipq40xx, ipq806x, lantiq, qualcommax and qualcommbe moved their board DTS to a dedicated `dts/` directory on main after openwrt-25.12 branched, so a DTS backport to 25.12 must relocate the file into `files[-<kver>]/arch/<arch>/boot/dts/<vendor>/` and must not carry main's DEVICE_DTS_DIR change
learned: openwrt/openwrt#24437, 2026-08-20 (mediatek kernel gap added from #24548, 2026-08-22; kernel gap corrected + ipq40xx divergence from #25511, 2026-10-07)
verified: git ls-tree -r --name-only upstream/main | grep -oP '^target/linux/[^/]+/dts/' | sort -u  (compare with the same on upstream/openwrt-25.12); for t in ipq40xx ipq806x qualcommax qualcommbe lantiq; do git show upstream/main:target/linux/$t/Makefile | grep KERNEL_PATCHVER; done
---

`openwrt-25.12` branched from main on 2025-11-23 (`c25265953b`). After that, five
targets moved their board device trees out of the kernel `files` overlay into a
dedicated `target/linux/<plat>/dts/` directory on main:

| target | commit on main | 25.12 still uses |
|---|---|---|
| ipq806x | `5e8dde7094` (2026-02-15) | `files-6.12/arch/arm/boot/dts/qcom/` |
| ipq40xx | `6c982c7db4` | `files-6.12/arch/arm/boot/dts/qcom/` |
| qualcommax | `a66e30631c` | `files-6.12/arch/arm64/boot/dts/qcom/` |
| qualcommbe | `041ef9648d` | `files-6.12/arch/arm64/boot/dts/qcom/` |
| lantiq | — | `files/arch/mips/boot/dts/lantiq/` (unversioned `files/`) |

**mediatek is not on this list** — it moved to `target/linux/mediatek/dts/` *before*
25.12 branched, so the directory exists on the release branch and a filogic new-device
backport keeps the upstream path unchanged. There `DEVICE_DTS_DIR := ../dts` is a
required *per-device* line on both branches, because `Device/Default` in
`target/linux/mediatek/image/Makefile` still sets `$(DTS_DIR)`; 154 of the 188
`define Device/` blocks in `filogic.mk` carry it. Check `git ls-tree` before assuming a
target needs the relocation.

The move comes with an image-Makefile change that is easy to drag along by mistake:
`Device/Default` on main has `DEVICE_DTS_DIR = ../dts` (plus, for ipq806x, a
`DTS_DIR := $(DTS_DIR)/qcom` line at the top of `generic.mk`), while 25.12 still has
`DEVICE_DTS_DIR = $$(DTS_DIR)/qcom`. A new-device cherry-pick onto 25.12 is therefore
correct when it (a) puts the `.dts` under the target's `files*/arch/.../boot/dts/<vendor>/`
directory, and (b) leaves `DEVICE_DTS_DIR`/`DTS_DIR` alone. `DEVICE_DTS` itself is
unchanged — it still resolves from `SOC` plus the device name on both branches.

The relocation is the *one* legitimate deviation from "backport diffs match upstream
verbatim" for these targets. The DTS body should still be byte-identical to the
**cherry-picked commit**:
`diff <(git show <picked-sha>:target/linux/<p>/dts/<f>.dts) <(git show HEAD:target/linux/<p>/files-*/arch/*/boot/dts/*/<f>.dts)`.
Do not diff against `upstream/main`'s *current* file. `main` keeps editing these files, and some of
those edits must not reach 25.12. Measured for ipq40xx on 2026-10-07 (#25511, Deco M5):
- `ed21d383c4` drops `&crypto`/`&cryptobam` from 73 boards. It is premised on `ce120be361`
  (removed `CRYPTO_DEV_QCE`), which is `main`-only; 25.12's `config-6.12` still has
  `CONFIG_CRYPTO_DEV_QCE=y`, so the enabled nodes are correct there.
- `0bcc77d530` moves MAC nvmem from switch ports to `&gmac` on 8 boards. It is `main`-only,
  so 25.12 siblings still use the swport form.
- `kmod-leds-lp5521` (`6a5a1dc1cc`) and the ipq40xx modularisation `ba7cdae88f` are
  `main`-only, so a built-in `CONFIG_LEDS_*=y` is the right form on 25.12.

**Kernel gap, corrected 2026-10-07.** The old claim was "both branches pin 6.12 for these five
targets". That is now true only for **ipq806x**. On `main`, ipq40xx (since `80c8eceeda`,
2026-07-11), qualcommax, qualcommbe and lantiq are on **6.18**, while 25.12 has all five on 6.12.
So compile the DTS against the 6.12 tarball plus the target's `patches-6.12` (ipq40xx: six patches
touch DTS, all apply at fuzz 0 on 6.12.108). Filter them with
`filterdiff -p1 -i 'arch/arm/boot/dts/*' -i 'include/dt-bindings/*'` and put `files-6.12/…/qcom` first
on the cpp include path. See [[dts-compile-headers-only]].

**mediatek is the exception and must be compiled, not assumed:** `main` moved it to
`KERNEL_PATCHVER:=6.18` while `openwrt-25.12` is still on **6.12** (`.94` as of
2026-08-22), so a filogic board DTS backport is being built against a different kernel
than the one it was merged for. Its SoC dtsi is *not* self-contained — `mt7981b.dtsi`
comes from `target/linux/mediatek/patches-6.12/117-complete-mt7981b-dtsi.patch` — so the
tarball-plus-series recipe in `verify.md` is required. Measured on 6.12.94: 7 of the 153
`patches-6.12` patches fail to replay (Fidelix spinand, four mt7987/PCS, mt7987 eth, the
mt7986 wm8960 audio patch) and none is in an mt7981 include chain, so the compile is
still valid. Compile a *sibling board already on the branch* too and diff the dtc warning
sets — that is what shows a warning is pre-existing convention rather than new.
