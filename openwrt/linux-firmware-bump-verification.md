---
name: linux-firmware-bump-verification
type: tooling
description: A linux-firmware version bump is settled by three checks — the signed sha256sums.asc on kernel.org (no download), a `tar tf` reference sweep (run over *current main's* .mk files) because OpenWrt installs named paths and never runs copy-firmware.sh, and the cgit `qt=range` log for the commit list; plus `diff -rq` for the exact changed set, the PKG_RELEASE rebase conflict a sub-package addition causes, which CI job really compiles the sub-packages, and the `PKG_LINUX_FIRMWARE_SUBDIR` non-issue
learned: openwrt/openwrt#25125 (linux-firmware 20260810 -> 20260910), 2026-09-12; openwrt/openwrt#25224 (20260910 -> 20260916), 2026-10-13
verified: curl sha256sums.asc matched PKG_HASH and an independent re-hash of the tarball (#25125, #25224); all 235 `$(PKG_BUILD_DIR)/…` refs of upstream/main 2026-10-13 resolve via out/openwrt/linux-firmware-ref-sweep.py; `git merge-tree --write-tree upstream/main HEAD` reproduced the PKG_RELEASE conflict
---

`package/firmware/linux-firmware` is a bump with no patches and no `PKG_MIRROR_HASH`, so
[[package-version-bump-verification]]'s GitHub-asset step does not apply. Three checks cover it.

**1. `PKG_HASH` — one curl, no download.** kernel.org publishes a PGP-clearsigned checksum
list covering *every* release, past and present:

```sh
curl -sS https://cdn.kernel.org/pub/linux/kernel/firmware/sha256sums.asc |
    grep -E '2026(0810|0910)'
```

It carries both the old and the new value, so the bump's two changed lines are settled in
one request, and it doubles as "is 20260910 actually the newest release?" (`grep -oE
'linux-firmware-[0-9]{8}\.tar\.xz' | sort -u | tail`). The `dl` cache is the usual
circular-evidence trap; this file is not. Downloading the tarball takes ~3 min for 650 MB if
you want the independent re-hash as well.

**2. The reference sweep — the only way this package breaks the build.** OpenWrt's
`Build/Compile` is **empty** and each of the 21 `.mk` files `$(INSTALL_DATA)`s named paths
straight out of `$(PKG_BUILD_DIR)`. Upstream's `copy-firmware.sh` never runs, so WHENCE
`Link:` aliases are never materialised — a file upstream deletes or renames is a hard
`install: cannot stat` failure. Extract every `$(PKG_BUILD_DIR)/…` token and fnmatch it
against a listing of both tarballs:

```sh
tar tf linux-firmware-NEW.tar.xz > new.txt   # ~2 s, xz decompresses threaded
grep -ohE '\$\(PKG_BUILD_DIR\)/[^ )]+' package/firmware/linux-firmware/*.mk
```

233 refs in the 20260910 tree, 235 on main by 2026-10-13. **Sweep the `.mk` files of current
`upstream/main`, not the PR's base**: sub-packages get added between a bump PR's base and
its merge (#25224: `rtl8261c-firmware` e14c703225 and `panthor-firmware` 43fef80eaf, with
`arm/mali/arch*/` as a trailing-`/` directory glob), and those are what the merged tree
builds. A ready script is `out/openwrt/linux-firmware-ref-sweep.py <mkdir> <old.tv> <new.tv>`
(takes `tar tvf` listings, prints misses plus per-ref count/byte deltas). In its ref regex
the `\$\([A-Z_]+\)` and `\\ ` alternatives must come *before* the generic `[^ )]` class,
or the escaped-space and SUBDIR refs show up as false misses. Three parsing traps: an escaped space
(`brcmfmac43455-sdio.MINIX-NEO\ Z83-4.txt` in `broadcom.mk`), refs inside shell `for` loops
with a trailing `;` (`i915/*_dmc*.bin;` in `intel.mk`), and `$(PKG_LINUX_FIRMWARE_SUBDIR)` —
see below. Report glob refs whose *match count* changed too: that is how a removal shows up
in `intel/ibt*.sfi` (43→41) without breaking anything. Doing the same over `tar tvf` sizes,
grouped per `Package/<name>/install`, gives the per-package installed-size delta, which is
the honest answer to "does this grow images?" (20260910: only `amdgpu-firmware` +4.8 MB and
`ibt-firmware` −2.0 MB move, and neither appears in any `target/` or `config/` package list;
every ath1xk / mt76 / rtl / brcm package was byte-identical). Size equality is not content
equality, though: for the exact set, extract both tarballs in parallel into `$SCRATCHPAD`
(~1.2 GB each, tmpfs has room) and `diff -rq --no-dereference` them. 20260916 vs 20260910 is
102 lines: 85 amdgpu + 3 `intel/vpu` blobs changed, zero files removed.

**3. The commit list — kernel.org cgit answers a range query.** git.kernel.org is reachable
from the sandbox (unlike lore, per [[linux-git-origin-master-not-local-master]]), and a full
linux-firmware clone is not needed:

```sh
curl -sS "https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/log/?qt=range&q=20260810..20260910"
curl -sS "...&ofs=50"      # 50 entries per page
curl -sS ".../log/<path>?h=<tag>"   # which commit last touched a removed file
```

Scrape `commit/\?id=([0-9a-f]{40})'[^>]*>(subject)</a>`; subjects are truncated at ~70 chars
so compare prefixes. Strip `Merge branch` to get the non-merge set the commit body should
list. The convention the author follows is `git log --no-merges --pretty=oneline
--abbrev-commit <old>...<new>`, newest first. Most bumps put that command line verbatim
at the top of the body, but the merged 20260910 bump d6f8e7b7be omitted it, so its absence
is not a finding. For 20260910..20260916 the scrape gave 100 commits / 17 merges, and the
83 non-merge SHAs matched the body in order.

**CI is worth more here than usual.** openwrt's `.github/workflows/packages.yml` only
`uses:` `openwrt/actions-shared-workflows/.github/workflows/packages.yml@main`. The
`build_all_kmods`/`build_all_modules`/`build_full: true` inputs are set in *that* file
(lines 44-46, `gh api repos/openwrt/actions-shared-workflows/contents/...`), so
malta/be and x86/64 really do compile every sub-package — contrast
[[ci-builds-one-subtarget-per-target]], which is about the *kernel* workflow. The blind spots
are only the `@TARGET_*`-gated ones: `ixp4xx-microcode-{ethernet,wan}`,
`mt7987-2p5g-phy-firmware`, `mt7988-2p5g-phy-firmware` (5 files total — check by hand).

**Open bump PRs go stale on `PKG_RELEASE`.** A sub-package addition bumps `PKG_RELEASE`
(e14c703225: 1→2, c7189066a5 before it). That line is the context right under the
`PKG_VERSION` hunk, so every open bump PR then conflicts. The resolution is `PKG_RELEASE:=1`,
following the package's precedent 452ec3a423 (20260810 reset 2→1). CI on the PR's old base
never built the newly added packages, so cover them with the main-side sweep above.
@hauke handled exactly this conflict on #25224 by commenting "Please rebase on current main
branch" (2026-10-12), not by fixing it on apply, so ask the author to rebase. On the
re-review, an empty `git diff <old-base> <new-base> -- package/firmware/linux-firmware/`
plus an unchanged `PKG_HASH` carries the previous sweep forward, and the new-head
`Build all core packages` run then really compiles the packages main added.

**`rtl_nic/rtl8261d.bin` (new in 20260916) is unpackaged and unrequested.** No `rtl_nic`
glob matches it (`rtl812*` ≠ `rtl826*`), and neither OpenWrt nor Linux v7.3-rc6
`drivers/net/phy/realtek/` requests it. The only realtek PHY firmware name there is
`rtl_nic/rtl8261c.bin`. Recheck with `git grep rtl8261d.bin` when a realtek PHY backport
lands.

**Known non-issue: `PKG_LINUX_FIRMWARE_SUBDIR`.** Used at `broadcom.mk:192-193` only, and
defined **nowhere** in the tree (grep `--include='*.mk' --include='Makefile'` over the whole
checkout). It expands to empty, yielding `$(PKG_BUILD_DIR)//brcm/bcm43xx-0.fw`, which installs
fine. A leftover, not a bug — do not report it as one.

**24.10 QCN9274 packaging compatibility (verified #25530, 2026-10-29).**
The `linux-firmware-20241110.tar.xz` archive contains regular files
`ath12k/QCN9274/hw2.0/{firmware-2.bin,board-2.bin,Notice.txt}` (15,224,888,
292,160 and 156,458 bytes respectively). The backports-6.12.96 tarball has
`ATH12K_HW_QCN9274_HW20` with `.fw.dir = "QCN9274/hw2.0"` in ath12k/hw.c,
and fw.h/fw.c define and request API2 `firmware-2.bin`. Thus the combined
firmware blob is already supported by that driver pin. Verified by `tar -tvf`
on the firmware archive, `tar -xOf` on those backports files, and executing
the qca_ath12k.mk install macro against extracted firmware with GNU make
and `install -m0644`; all three files install successfully. This checks
packaging and loader-path compatibility, not operation on hardware.
