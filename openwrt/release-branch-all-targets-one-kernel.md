---
name: release-branch-all-targets-one-kernel
type: convention
description: On `openwrt-25.12` every target is on 6.12 (45 of 45), where `main` splits 13/32 between 6.12 and 6.18 — so a 6.12 change reviewed on `main` was audited against a third of the targets it hits on the release branch, and a `*-6.18/`-only fix on `main` reaches nothing there
learned: openwrt/openwrt#25055, 2026-09-11; #25502 (25.12 .108→.111), 2026-10-03
verified: grep -rlE 'KERNEL_PATCHVER *:?= *6\.12' target/linux/*/Makefile | wc -l   # 45 on openwrt-25.12, 13 on main
---

A release branch freezes the kernel; `main` does not. Measured on 2026-09-11:

    openwrt-25.12   45 targets, all KERNEL_PATCHVER 6.12, and no kernel-6.18 file at all
    main            13 targets on 6.12, 32 on 6.18 (kernel-6.18 pinned at .44)

Three consequences, each of which changed a finding on #25055:

**A per-target audit done on `main`'s 6.12 covers a third of the branch.** The 6.12 casualty
list from a `main` review (bmips, lantiq, ipq806x, siflower, bcm53xx, …) is *not* the list
for the same commit on 25.12, where ramips, ath79, mediatek, ipq40xx, qualcommax, realtek,
mvebu, octeon, airoha, mpc85xx and the rest are 6.12 too. Re-run the sweep against the
branch's own tree. See [[nvmem-fixed-layout-is-a-layout-driver]] for the case where exactly
one driver in that added set turned out to be unguarded.

**A fix that landed on `main` in a `*-6.18/` directory does nothing for the branch.** The
backport has to move it to the `-6.12` dir — which is a legitimate deviation from "backport
diffs match upstream verbatim", not a defect. On #25055 three of the four fixes were
relocated that way (`pending-6.18` → `pending-6.12`, `backport-6.18` → `backport-6.12`,
`octeon/patches-6.18` → `patches-6.12`) and two were byte-identical afterwards.
For a one-line subtarget `config-6.18` change, a plain `git cherry-pick` can land the line
in 25.12's `config-6.12` through rename detection. `git merge-tree --write-tree
--merge-base=<sha>^ upstream/openwrt-25.12 <sha>`, then diffing the resulting tree, shows
which file it reaches (sunxi/cortexa53 on #25588: clean, line in `config-6.12`).

**A driver fixed on `main` long ago may never have reached the branch.** `main`'s 6.12
targets keep getting fixes as a side effect of ordinary work; a target that is 6.18 on `main`
and 6.12 on the branch gets none of them. The check is
`git log --oneline upstream/openwrt-NN.NN..upstream/main -- <path>` on the specific file, or
`--grep=<mechanism>` over the range — not `merge-base --is-ancestor` on a SHA, which answers
"no" for every cherry-picked backport. On #25055 that turned up `0780972fd5c5` (2026-02-07),
seven months older than the bump that made it load-bearing.

**A 6.12 point-release bump picked from `main` leaves the 25.12-only targets unaudited.**
`main`'s 6.12 bump commits never touch the `config-6.12` or `patches-6.12/` of targets that are
6.18 on `main`, so the backport needs its own sweeps against the branch's tree: upstream-merged
patches, the Kconfig sweep and per-target refreshes ([[kernel-bump-semantic-overlap-audit]]).
On #25502 (.108→.111) that turned up four patches that `main` never needed to handle on 6.12:
`mvebu/101`, `airoha/220-08`, `ath79/900` and `econet/310`. It also found config lines only
25.12 has: sunxi/d1 `CRYPTO_DEV_SUN8I_{CE,SS}_PRNG` (deleted in 6.12.109) and starfive
`PTDUMP_CORE` (renamed `PTDUMP` in 6.12.110).
Where `main` already met the same upstream change on its **6.18** side, that commit is the
precedent for the 25.12 handling: `1484cf136d` (sunxi/d1 PRNG lines), `910fe6ce7b`
(starfive `PTDUMP`), `ddbf9c8557` (dropped bcm27xx's capture_clear patch), `411a8112dd`
(dropped ath79 `900`'s `tcp_sack()` hunk, rebased econet `310`).

Shape on the branch: 6.12.104 through .108 each landed on `openwrt-25.12` as a single commit
with the 25.12-only refreshes folded in (#25055). Separate "pending fix" commits leave the
bump commits unbisectable. On #25502, the .110 and .111 picks each failed `patch` on 3–4
target patches when replayed alone.

The branch point is the thing to date first:

    git log -1 --format='%H %ad %s' --date=short $(git merge-base upstream/main upstream/openwrt-25.12)
    # c25265953b9c 2025-11-23 libcap: update to 2.77

Related: [[ci-builds-one-subtarget-per-target]] — the matrix filters by kernel version grepped
out of the changed *paths*, so on a branch where everything is 6.12 a `*-6.12/` diff does
produce a job per target, but still only the alphabetically first subtarget, and on #25055
four targets (airoha, econet, qualcommbe, uml) got no job of any kind out of 45.
