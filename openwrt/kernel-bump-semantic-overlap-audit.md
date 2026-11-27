---
name: kernel-bump-semantic-overlap-audit
type: subsystem
description: The whole audit of a stable point-release bump is five cheap sweeps beyond the patch replay — file-level overlap with the changed upstream files, subject-level and SHA-level checks for now-redundant patches, a Kconfig-only diff for the "New kconfig symbol" section, and the assembled source for patches whose payload the bump invalidated
learned: openwrt/openwrt#24929 (6.12 .105→.107), 2026-08-29; SHA sweep + target enumeration added #24993 (.107→.108), 2026-09-05; SHA-sweep blind spot + merge-tree step and payload-collision sweep added #25179 (.108→.111), 2026-09-27; #25502 (25.12 .108→.111), 2026-10-03; removed-exports sweep, fast rg filter, flowtable/700 oracle #25553 (.111→.112), 2026-10-04; function-overlap automation + sweep-6 rc note #25551 (6.18 .54→.55), 2026-10-04; .112 25.12-only rebases + ath79 900 ruling #25502 round 2, 2026-10-06; listnewconfig sweep 3b + merge-file correction to sweep 6 #25815 (6.18 .55→.56), 2026-10-13
verified: git --git-dir=stable.git diff v6.12.105..v6.12.107 -- '*Kconfig*'   # the only hit was a `range` added to an existing symbol
---

`patch -F0` proves a bump *applies*. These sweeps are what prove it is *right*,
and together they take a couple of minutes.

**1. File overlap → the semantic-conflict candidates.** Intersect
`git diff --name-only <old-tag>..<new-tag>` with every `^--- a/` path in the 6.12
patch dirs. On a typical release pair this is tiny — 99 changed files reduced to 6,
hit by 12 patches. Then read the upstream commit for each and check *which function*
it lands in versus which function each patch touches. That is the whole test: on
#24929 the pl011 DMA-teardown fix was confined to `pl011_dma_shutdown()` and none of
the five bcm27xx pl011 patches so much as names `dmaengine_terminate*`.

**1b. Automate the function test, then read across functions by hand.** For each overlapping
(target, file), map two line sets onto the enclosing functions of the *pristine* NEW file:
- the upstream hunks, from the new side of `git diff -U0 OLD NEW -- <file>`;
- the OpenWrt delta, from the old side of `diff -U0 <pristine NEW> <assembled NEW>`.

A function is a `{` at column 0 plus the identifier before the `(` just above it, up to the
next `}` at column 0. Intersect the two sets. On #25551 (6.18 .54→.55) this cut 29 overlapping
files to 4 functions (`mtk_probe`, `airoha_npu_probe`, `tg3_init_one`, `bcmgenet_probe`) in
seconds, on all 41 targets.

Its blind spot is coupling *between* functions. The step_wise hysteresis patches (mvebu `350`,
bcm27xx `0583`) edit `thermal_zone_trip_update()`, while 6.18.55's `fb1e2df8e2e2` changed
`get_target_state()`, which consumes the patch's `throttle`. The tool does not see that, so still
read the callers. In that case the two compose: a cleared trip now yields
`THERMAL_NO_TARGET`, which disarms the patch's `old_target != THERMAL_NO_TARGET` re-throttle.

**Offsets are arithmetic you can check.** The rndis hack's `+4` was exactly the four
lines `c5398ce6db76` inserts above it (1 `#include`, 1 declaration, 2 in a condition).
When the number does not decompose, look harder.

**2. Subject overlap → patches upstream has merged.** Compare the upstream commit
subjects in the range against every patch's `Subject:`:

```sh
git --git-dir=stable.git log --format='%s' OLD..NEW | sort > up.txt
for f in target/linux/generic/{backport,pending,hack}-6.12/*.patch \
         target/linux/*/patches-6.12/*.patch; do
  sed -n 's/^Subject: \(\[PATCH[^]]*\] \)\?//p' "$f" | head -1
done | sort -u > tree.txt
comm -12 up.txt tree.txt
```

A hit is a patch that should be *deleted* with an "Upstream merged patches:" entry in
the commit message — the replay will not tell you, because a merged patch usually
still applies in reverse-detectable form or fails loudly, but a *renamed* one just
duplicates the change.

**The same subject sweep is how you screen a *candidate* backport — never
`merge-base --is-ancestor <mainline-sha> <stable-tag>`.** Stable rewrites the commit, so
the mainline SHA is never an ancestor of a stable tag and that test answers "no" for
everything, including patches the series already carries. Burned on #24800 (2026-09-15):
two of five proposed flowtable backports (`53b3e60edb67` "fix offloaded ct timeout never
being extended", `e409c23c2d06` "zero device address for non-ether case") were already in
6.18.x, which only showed up when the subjects were compared against
`log --format='%s' v6.18..v6.18.51`. Reading the function in the target tag is the
belt-and-braces check.

**2b. SHA overlap → the same question, but self-validating.** Subject matching is
exact-string and misses a patch whose `Subject:` was edited. Every
`backport-<X.Y>/` patch starts `From <40-hex> …` naming the *mainline* commit, and a
stable commit's body says `commit <mainline-sha> upstream.`, so intersect the two:

```sh
git --git-dir=stable.git log OLD..NEW --format='%H%n%b' \
  | grep -oE '\b[0-9a-f]{40}\b' | sort -u > range-shas.txt      # ~200 SHAs for 100 commits
for p in target/linux/generic/backport-6.12/*.patch target/linux/*/patches-6.12/*.patch; do
  sha=$(head -1 "$p" | grep -oE '^From ([0-9a-f]{40})' | cut -d' ' -f2)
  [ -n "$sha" ] && grep -qx "$sha" range-shas.txt && echo "MERGED BUT STILL PRESENT: $p"
done
```

Its virtue is that it **proves itself**: the mainline SHAs of the patches the PR
*deletes* must appear in `range-shas.txt`. If they do not, the sweep is broken and a
zero result means nothing. On #24993 both (`a42896bebfcc`, `3e91ec3e7d80`) were
there and no other patch matched. Note `tag --contains <mainline-sha>` is useless
here — a stable branch carries a cherry-pick with a different SHA, so it answers "no"
for every backported commit.

Also worth 30 s: strip the `+`/`-` payload of the deleted patch and of the stable
commit and `diff` them. Byte-identical proves the release merged the *whole* patch,
not a variant — which is the thing a clean replay cannot tell you. A variant that
adds an `IS_ENABLED(CONFIG_<wifi driver>)` guard is a regression for OpenWrt, not
a match (6.18.53, ath79 `341`): see [[kernel-is-enabled-wireless-guard-dead]].

**3. `-- '*Kconfig*'` on the range → the "New kconfig symbol:" section.** That single
path filter catches every symbol added/renamed/removed across the tree. If it is empty
or only touches an existing symbol's attributes, the absence of a kconfig section in
the commit message is correct, not an omission. Watch for a new `range`/`default` on a
symbol OpenWrt *does* set: grep `target/linux/generic/config-<X.Y>` for it and check
the value still satisfies the constraint (on #24929 `CONFIG_KCOV_IRQ_AREA_SIZE=0x40000`
was inside the new `range 0x80 0x1000000`, and `CONFIG_KCOV` was unset besides).

The other shape to check is a **removed `select`**, which can strand a
`CONFIG_FOO=y` line that only existed because something selected it. Resolve it by
hand rather than assuming: on #24993 `bb474dcd9d02` dropped `select CRYPTO_RNG` from
`CRYPTO_DEV_QCOM_RNG`, and ipq806x is the only 6.12 target setting
`CONFIG_CRYPTO_DEV_QCOM_RNG=y` — but it also sets `CRYPTO_DRBG=y` and
`CRYPTO_JITTERENTROPY=y`, both of which still select `CRYPTO_RNG`, so nothing went
stale. `git --git-dir=stable.git grep -n 'select CRYPTO_RNG$' <tag> -- '*Kconfig*'`
enumerates the alternative selectors in one command.

**3b. Which subtarget configs need a new *prompted* symbol: `listnewconfig` at both tags.**
Grepping configs for the `depends on` works, but this is exact. Merge OpenWrt's config the way
`LINUX_CONF_CMD` does (`perl scripts/kconfig.pl + + generic/config-X.Y <t>/config-X.Y
<t>/<s>/config-X.Y > cfg`). Then run `make -s -C <tree> ARCH=<arch> KCONFIG_CONFIG=cfg listnewconfig`
in a `cp -al` copy of the pristine OLD tree and of the NEW tree, and `comm -13` the two outputs. The
pristine tree reports a few pre-existing names, which the comparison cancels out (armsr/armv8:
`ARM64_PA_BITS_52`, `FRAME_WARN`, `PCS_RZN1_MIIC`). This takes ~1 min for 18 arm64 subtargets.
- On #25815 (6.18 .55→.56) this found exactly one line: armsr/armv8 needs `CONFIG_ARM64_ERRATUM_3821522=y`.
- It is the only 6.18 subtarget with `CONFIG_ARM64_AMU_EXTN=y`, so every `depends on ARM64_AMU_EXTN`
  erratum lands there alone.
- CI builds only `(armsr, armv7)`, so it never sees these symbols.
- Without the line, kbuild's `syncconfig` prints `Restart config...` and asks `… (NEW)`. With stdin at
  EOF it prints `Error in reading or end of file.` and takes the default. So an interactive build
  stops, and a non-interactive one passes silently.
- Precedent for adding the line in the bump commit itself: `c430788f5d` (6.18.36,
  `ARM64_ERRATUM_4118414`).
- A refresh also records any newly selected hidden symbol, e.g.
  `ARM64_WORKAROUND_BROKEN_AMU_CONSTCNT=y`, the same way it records `ARM64_WORKAROUND_REPEAT_TLBI=y`.

**4. Read the assembled file for any patch whose payload the bump invalidated.** A
patch can renumber cleanly and still reference an identifier upstream just deleted —
`patch` only matches context lines, never the `+` payload. #24929's case:
`76a91352fbd6` converted `sc16is7xx_port_irq()` to `guard(mutex)` and removed
`bool rc`, so a bcm27xx patch adding `rc = false;` between two untouched context lines
kept applying. The fix is `return false;` (the guard releases the lock on return), and
the way to confirm it is to `sed -n` the function out of the replayed tree, not to read
the diff. The class of upstream commit to watch for is any cleanup that deletes a local
or a label — `Stable-dep-of:` in a stable commit means such a refactor came along for
the ride behind a fix.

**Automated form of sweep 4.** It took ~1 min on #25502 and needs no assembled tree. For
each changed file, compute `identifiers(OLD) − identifiers(NEW)`. Tokenise the
`git show <tag>:<file>` text after stripping comments and strings. Then intersect that with the
identifiers on the `+` lines each patch adds *to that same file*. Also intersect the identifiers
removed from changed `.h` files with all payloads, and keep only those that `git grep -w` no longer
finds anywhere in NEW. Positive control: on 6.12 .108→.111 it flagged exactly
`bcm27xx/950-0086`'s `capture_clear` (removed by `0662b3dd0c61`). That is the field whose
6.18 counterpart broke the bcm2708 build on #24800. Its only noise was an English word in Kconfig
help text. The sc16is7xx `rc` case from #24929 is the same shape and would have been caught.

Two footnotes from the same PR: `CONFIG_SERIAL_SC16IS7XX` is `# not set` in
`config-6.12` with no target override and no kmod, so that breakage was latent and
CI could never have caught it; and a payload edit like this still has to be *byte-exact*
quilt output, which the `diff -up` regeneration in
[[kernel-patch-apply-check-without-buildroot]] settles.

**Trap when enumerating which targets are on a series.**
`grep -rl 'KERNEL_PATCHVER:=6.12' target/linux/*/Makefile` is wrong — `tegra` writes
`KERNEL_PATCHVER := 6.12` with spaces and is silently dropped, which understates the
target list (11 instead of 12 on 6.12 as of 2026-09). Use
`grep -rlE 'KERNEL_PATCHVER *:?= *6\.12'`, and remember `KERNEL_TESTING_PATCHVER`
separately. Conversely a `patches-<X.Y>/` directory does **not** mean the target is on
that series: kirkwood and mpc85xx still carry `patches-6.12/` while their Makefiles say
6.18, so replaying those dirs is harmless but proves nothing about a built kernel.

**SHA-sweep blind spot: a `From` SHA that is not the mainline one.** On #25179
`backport-6.12/720-04-…Re-organize-MediaTek-ethernet-phy-d.patch` starts
`From e062f073dc0d…`, while stable `eceb15fbc345` says `[ Upstream commit 4c452f7ea862… ]`,
so sweep 2b cannot see it, and its payload also differs from the stable commit because
the pre-reorg file had drifted. What proves such a deletion is to assemble the affected
directory twice with `filterdiff` + `patch -F0`: once from base's series at the old tag and
once from the PR's series at the new tag. Then `diff -ru` the results. The only
differences must be the upstream commits in the range that touch those files (here:
the MT7530 EEE fix and an `nvmem_cell_put()` reorder). That takes about 10 s for `drivers/net/phy`.

**Run `git merge-tree --write-tree --name-only upstream/main HEAD` first.** A bump PR
sits open for weeks while `main` keeps changing the 6.12 dirs. On #25179, 178 commits
had landed, among them `6a31f03522` "bcm53xx: remove 6.12 files" (2026-09-21), so
refreshes of `bcm53xx/patches-6.12/*` became modify/delete conflicts. Replay the
*merged* tree too: archive the tree `merge-tree` prints, delete what `main` deleted, and
replay. `main`'s newer 6.12 patches, such as `pending-6.12/303-/304-…vdso-keep-the-prefix-map-flags`,
only get checked against the new tag that way. The 6.12 target set keeps shrinking under an
open bump PR. bcm53xx dropped 6.12 on 2026-09-21 (`6a31f03522`) and bmips on ~2026-09-27
(`c54aabf4ef`, which removes `patches-6.12/`). Tegra gained 6.18 as its testing kernel. As of
`101929399c`, `main`'s 6.12 targets are at91, bcm47xx, bcm4908, imx, ipq806x, loongarch64 and
tegra, plus kirkwood's leftover `patches-6.12/`. At `5edcc1c43c` (2026-10-04) the seven are
unchanged and kirkwood's `patches-6.12/` is gone (only tegra also has a testing kernel, 6.18).
Re-derive the list with the grep above on each round. Don't copy it.

**Fast form of the "gone from the whole tree" filter.** One `git grep -qw` per removed
identifier ran past 10 minutes on .111→.112 (707 identifiers). Instead, write the removed
identifiers to `rem.txt` and run one
`rg -o -w -N --no-filename -f rem.txt -g '*.[chS]' -g 'Kconfig*' -g Makefile <extracted NEW tree> | sort -u`.
Then `comm -23` the two lists. This takes ~1 s. Sort both lists under `LC_ALL=C`, or `comm`
silently reports the wrong set.

**Removed exports reach past the patch series.** A stable release can rename an
`EXPORT_SYMBOL`. .112 renamed `page_pool_alloc_netmem` → `…_netmems` as a Stable-dep-of a bnxt
fix, and `qcom_scm_pas_metadata_release` → `qcom_pas_metadata_release`. Sweep 4 only checks
patch payloads. Out-of-tree kmods are only compiled on 6.12 targets by the build, so list
`git diff OLD NEW | grep -E '^[-+]\s*EXPORT_SYMBOL'` and grep the gone names (with the
`rem.txt`/`rg` list above) in four places:
- `target/linux/generic/files*` and the 6.12 targets' `files*`;
- `package/kernel/`;
- the extracted `backports-<ver>.tar.zst` (which also carries the mt76 drivers);
- the `mt76-<date>~<sha>.tar.zst` from `/home/hauke/openwrt/dl`.

On .112 there were 141 vanished identifiers, including 5 exports, with zero consumers.

**nf_flow_table_core.c vs `pending/700` and `hack/650`.** When stable changes this file, the
other series' copy of `700-netfilter-nft_flow_offload-handle-netdevice-events-f.patch` is the
oracle for the manual rebase. On .112 (stable `8274cdc5f9c5`, which adds `rcu_barrier()` to the
module exit) the 6.12 and 6.18 copies came out with byte-identical `+`/`-` payloads:
`unregister_netdevice_notifier()` goes *before* `rcu_barrier()`. A naive `patch -F3` merge
instead drops `rcu_barrier()` into `nf_flow_table_module_init()`'s error path. `hack/650`
(xt_FLOWOFFLOAD) handles flows only through the exported `flow_offload_alloc()`/`_free()`.
It never puts `flow->ct` itself, so ct-lifetime changes inside `flow_offload_free()` reach it
unchanged.

The exit order is a consistency point, not a bug. The `flowtables` list is filled only by
`nf_flow_table_init()`, whose callers (`nf_flow_table_inet`, `xt_FLOWOFFLOAD`) depend on this module.
The list is therefore empty by `nf_flow_table_module_exit()`, and the notifier would find nothing.
The 24.10 `pending-6.6/700` rebase for 6.6.158 (stable `a43cd2b67b91`, #25601) put the unregister
*after* `rcu_barrier()`. That is harmless; only report it as alignment with the other two copies.

**`drivers/net/phy/mediatek/` compiles into nothing on 6.12.** No 6.12 target sets
`MEDIATEK_GE_SOC_PHY` and no kmod builds it, the same as `NET_MEDIATEK_SOC`. The `720-*`
backports there only need to stay applicable and byte-exact. The LED-rules fix `bde5212360bd`
reached 6.12 in .112 (in `mtk-ge-soc.c`, so `720-05` has to carry it into `mtk-phy-lib.c`) and
6.18 in .54.

A refuted overlap from the same bump: `5edc1632901e` (b53 "fix error propagation from
`b53_fdb_dump()`", in 6.12.111) now returns the `-ENOENT` that `b53_arl_search_wait()`
gives at the normal end of every search. This is harmless, because `rtnl_fdb_dump()` acts only on
`-EMSGSIZE` and returns `skb->len`.

**5. Payload collision: upstream adds the same `+` line under another subject.**
`patch` matches only context, so a patch whose payload stable merged under a different
subject or SHA still replays cleanly and fails only at compile time. The 6.18.53 case
(openwrt/openwrt#25331) was `hack-6.18/890-serial-8250-add-UPIO_AU-case…` against stable
`9f67997353ca`, which produced `duplicate case value` on airoha. Sweeps 2/2b miss it.
To sweep for it: for each patch whose `+++ b/` files are in `diff --name-only OLD..NEW`,
take `Counter(NEW file lines) - Counter(OLD file lines)` (stripped) and report any added
line of 12 or more chars that appears there. Positive control: `case UPIO_AU:` on
v6.18.52→.54. Expect noise when upstream *creates* the file in the range, as with the
6.12.111 mediatek-PHY reorg, where every `720-*` line hits. Settle that case with the
assembled-dir diff above. On #25179 (6.12 .108→.111), nothing else hit.

**6. Per-file equivalence: base series + upstream file diff == PR series.** This generalises
the assembled-dir diff to every target in ~25 s. For each target and each file that is both
changed in `OLD..NEW` and touched by a patch in generic or that target, start from the file in the
*base* series assembled at OLD. Apply `git diff OLD NEW -- <file>` to it with `patch -F3`, and
`cmp` the result with the file in the *PR* series assembled at NEW. Byte-identical means the
PR's refreshes changed nothing beyond what upstream did. A mismatch must be one of the PR's
deliberate edits. On #25502 (25.12, .108→.111) 164 of 200 pairs were identical. All 36
mismatches were dropped-upstreamed patches (`patch` rc=1, and their Kconfig/Makefile/dts
came out unchanged), MAINTAINERS, manual rebases, or a revert. Build the base trees one at a
time; see the inode note in [[kernel-patch-apply-check-without-buildroot]].

Record `patch`'s rc separately from the `cmp`. A deleted "upstreamed" backport shows up as
rc=1 (its hunks are already in the base-assembled file, so they are skipped as reversed) *and*
an identical result. That combination on every target is the proof that the stable commit equals
the dropped patch in the built source. On #25551 it was `phylink.c` × 41 for `707`, with 630/630
pairs identical.

**CORRECTED (#25815, 2026-10-13): use `git merge-file -p <base-assembled@OLD> <pristine OLD>
<pristine NEW>` instead of `patch -F3`.** `patch -F3` makes false mismatches of two kinds:
- It re-applies an upstreamed payload a second time, at an offset, with rc=0. The result has
  duplicate `#define`/ID-table lines (`option.c` EG060W on .56).
- It lands a hunk at the wrong place with fuzz. On .56 a `spinand/core.c` hunk went in at offset
  103 with fuzz 2 and rewrote the wrong `return`.

`merge-file` collapses changes that are identical on both sides. Dropped upstreamed patches
therefore come out clean and identical, and the remaining conflict markers line up exactly with
the PR's manual rebases. On #25815 those were `304` vdso, bcm27xx `0110`, the `0008`→`b8cbeda043e4`
replacement, and the `702` hunk that followed `mtk_probe`'s moved dummy-netdev block.

**bcm27xx has an external oracle.** `raspberrypi/linux` merges stable into `rpi-<X.Y>.y`
within days. When `Makefile`'s `SUBLEVEL` there equals the bump target, fetch each overlapped file with
`gh api "repos/raspberrypi/linux/contents/<path>?ref=rpi-6.12.y" -H 'Accept: application/vnd.github.raw'`
and `cmp` it with the assembled bcm27xx file. On #25502 37/52 were byte-identical. The rest
were RPi downstream commits newer than OpenWrt's 950-* snapshot, or OpenWrt generic patches.
Sweep 6 showed none of them were introduced by the PR. The same fetch settles how RPi resolved a
stable change that breaks one of its downstream patches. In 6.12.110, `0662b3dd0c61`
removed pps-gpio's `capture_clear` field, which `950-0086` sets. RPi dropped its own hunk, and
`pps-gpio.c` in `rpi-6.12.y` is vanilla. main had already done the same for 6.18.52 in
`ddbf9c8557`, under "Dropped obsolete: …0082-added-capture_clear…".
The same works for `rpi-6.18.y`. On #25815 (.56, two days after release) it was already at
`SUBLEVEL = 56`, and every overlap file touched only by bcm27xx patches was byte-identical. That
included both manual resolutions, `overlay.c` and `bcmgenet.c`.

**The 6.18 bump threads double as a 6.12 checklist, but most of their casualties never
reached 6.12 stable.** Each item below was re-checked on #25502 with
`git log v6.12.108..v6.12.111 -- <path>` and came back empty or unrelated:
- flowtable "consolidate xmit path" (`net/netfilter/nf_flow_table*`);
- the `UPIO_AU` duplicate case (`set_io_from_upio()` has a single arm);
- the ath9k `IS_ENABLED(CONFIG_ATH9K_AHB)` guard (`gpio-ath79.c` has no ATH9K at .111);
- the i2c-designware definition move;
- mt7530 `lpi_interfaces`;
- the `mtk_clk_register_plls()` signature change;
- phylink PCS validation;
- `X86_AMD_PSTATE_DYNAMIC_EPP`.

What *did* reach 6.12 by .111: the SUN8I PRNG removal (.109), pps-gpio `capture_clear` (.110),
the GENERIC_PTDUMP rename (.110) and the MT7530 EEE fix (.111). Re-run the `git log` per
path for later ranges rather than trusting the list.

In .112, two more changes hit 25.12-only target patches (#25502):
- **qcom_scm** (`7265be88c656` renames `peripheral` → `pas_id`; `916e164acaeb` adds
  `struct qcom_scm_pas_context`): qualcommax `0185`/`0803`/`0811` need rebasing. Afterwards a
  sweep-4 hit on `peripheral` in `0803`/`0811` is harmless, because it is the parameter name of
  functions those patches *add*.
- **`devm_dma_request_chan()`**: microchipsw `0087` is now upstream, and it is another
  sweep-2b blind spot (`From 92da909…`, mainline `08bf1663c21a`).

bcm27xx `950-0246` (pwm-fan) re-anchors below upstream's new `pwm_fan_timer_cleanup()`. The
assembled file was byte-identical to `rpi-6.12.y` at .112.

**Maintainer ruling, ath79 `900-unaligned_access_hacks`.** When stable converts a site the
hack patches to `get_unaligned_*()`, drop that hunk instead of rewriting it to `net_hdr_word()`.
@hauke said so on #25502 (2026-10-04, "Please just drop this change"; "`get_unaligned_be32`
reads it unaligned"), matching main's 6.18.53 `411a8112dd`.

See also [[ci-builds-one-subtarget-per-target]] for why uml is worth replaying by hand.

**The same AMU erratum reached 6.12.113** (#25958, verified 2026-10-31).
On openwrt-25.12, `rg 'ARM64_AMU_EXTN' target/linux --glob '*6.12*'` finds
only generic's unset default and armsr/armv8's `=y`. Merging those three config
layers with `scripts/kconfig.pl + +` and comparing `make ARCH=arm64
KCONFIG_CONFIG=<merged> listnewconfig` on v6.12.112 and v6.12.113 produces exactly
one new line: `CONFIG_ARM64_ERRATUM_3821522=y`. `oldconfig </dev/null` confirms
the new prompt and EOF diagnostic; the resulting config also selects
`CONFIG_ARM64_WORKAROUND_BROKEN_AMU_CONSTCNT=y`. The hidden `CC_OPT_INLINE_MEMSET`
string added by the same release does not appear in `listnewconfig`.

**A refresh can apply at zero offset and still need semantic review.** In 6.12.118, bcm27xx VC4 patches 950-0604 and 950-0661 refreshed automatically, but the three-way comparison flagged stable relocating the scrambling shutdown beside the downstream BVB minimum-clock cleanup. The assembled powerdown disables scrambling and synchronously cancels its worker before dropping the clock minimum and gating clocks. The worker does not take the powerdown mutex. Verified against the assembled bcm27xx tree in openwrt/openwrt#26677.
