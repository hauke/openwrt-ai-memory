---
name: mtk-wed-version-map-and-patch-followers
type: subsystem
description: which MediaTek SoCs a `mtk_wed_is_v1/v2/v3_or_greater()` gate actually reaches (v2 = MT7981 + MT7986 only; MT7987 and MT7988 are v3), which in-tree patches touch `mtk_wed.c`/`mtk_wed_regs.h` and so must be checked after a new WED backport, and that `MTK_WDMA_GLO_CFG` is never rewritten wholesale
learned: openwrt/openwrt#24784, 2026-10-12
verified: git --git-dir=$HARNESS/linux.git show v6.18.55:drivers/net/ethernet/mediatek/mtk_eth_soc.c | grep -nE '^static const struct mtk_soc_data|\.version = ' | paste - -
---

`hw->version` in `mtk_wed.c` is copied from `eth->soc->version`, so a
`mtk_wed_is_v2()` gate covers exactly the `mtk_soc_data` entries with `.version = 2`.
In v6.18.55 those are **`mt7981_data` and `mt7986_data`**. `mt7988_data` is 3, and
mt2701/7621/7622/7623/7629/rt5350 are 1. OpenWrt adds mt7987 in
`target/linux/mediatek/patches-6.18/750-net-ethernet-mtk_eth_soc-add-mt7987-support.patch`
with `.version = 3`. So a "WED 2.0" or "v2-only" fix never reaches MT7987 or MT7988,
and a `_v3_or_greater` one reaches both.

**What follows a new `mtk_wed.c` backport.** As of `main` 2026-10-12, these are the
only patches in the tree that touch `mtk_wed.c` or `mtk_wed_regs.h`:

- `generic/backport-6.12/731-…MT7992-WED…` and `733-…dma-mask…`. These are v6.18
  backports, so 6.18 already has them natively.
- `mediatek/patches-6.18/944-net-ethernet-mtk_wed-move-dlm-a-dedicated-dts-node.patch`,
  plus its twin `patches-6.12/944` on `openwrt-25.12`. Its only `mtk_wed.c` hunk is at
  line 1329.

So a backport that inserts lines below ~1329 shifts nothing later in the series. Re-run
the census rather than trusting it:

```sh
git grep -l -E '^(\+\+\+|---) (a|b)/drivers/net/ethernet/mediatek/mtk_wed(_regs\.h|\.c)' upstream/main -- target/linux/
```

**`MTK_WDMA_GLO_CFG` is only ever bit-set or bit-cleared.** Every write in v6.18.55's
`mtk_wed.c` goes through `wdma_set`/`wdma_clr`, or the new `wdma_m32` mask-write:
`mtk_wed_dma_enable`, and the reset paths near lines 249, 371, 1050 and 1286. No
`wdma_w32(…GLO_CFG…)` exists. A field programmed in `mtk_wed_dma_enable()` therefore
survives a WED reset; that is not a gap to raise.

No 6.12 target on `main` enables `NET_MEDIATEK_SOC`. A `backport-6.12` WED patch on
`main` is applied but compiles into nothing, and it only matters for the `openwrt-25.12`
cherry-pick, where mediatek is on 6.12. See
[[kernel-patch-apply-check-without-buildroot]] for the replay and regen used to check
both, and [[release-branch-all-targets-one-kernel]].
