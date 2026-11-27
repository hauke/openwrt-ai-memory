---
name: kernel-patch-apply-check-without-buildroot
type: tooling
description: A generic kernel patch backport — or a whole kernel version bump — can be applied and read for real without a buildroot: extract from linux.git at the pinned point release and replay the series with `patch -F0`; regenerating with `diff -up` proves a refresh is byte-exact
learned: openwrt/openwrt#24781 and #24808, 2026-08-22; extended #24913, 2026-08-29; #25502 (25.12 .108→.111), 2026-10-03; whole-series byte-exact regen #25553, 2026-10-04; #25586, 2026-10-04
verified: git --git-dir=$HARNESS/linux.git archive v6.12.104 | tar x -C "$SCRATCHPAD/k"   # 5 s, 1.6 GB
---

"Applies cleanly" and "does what the commit message says" are both checkable for
a `target/linux/generic/{backport,pending,hack}-<X.Y>/` patch without unpacking a
kernel tarball or running the buildroot. Extract only the files the patch touches,
replay the existing series over them, then read the *result* rather than the diff.

```sh
V=$(sed -n 's/^LINUX_VERSION-6.12 = //p' target/linux/generic/kernel-6.12)   # e.g. .103
git --git-dir="$LINUX_GIT" archive v6.12$V drivers/mtd/nand/spi include/linux/mtd/spinand.h \
    | tar x -C "$SCRATCHPAD/k"
cd "$SCRATCHPAD/k"
for d in backport-6.12 pending-6.12 hack-6.12; do
  for p in "$O"/target/linux/generic/$d/*.patch; do
    filterdiff -i 'a/drivers/mtd/nand/spi/*' -i 'b/drivers/mtd/nand/spi/*' \
               -i 'a/include/linux/mtd/spinand.h' -i 'b/include/linux/mtd/spinand.h' "$p" \
      | patch -p1 -F0 -s || echo "FAILED $p"
  done
done
```

Three things that make it work:

- **The point release lives in `target/linux/generic/kernel-<X.Y>`**, and the
  linux.git mount has every stable tag, so `git archive <tag> <paths>` beats
  unpacking a tarball — seconds, and no 1.4 GB in the tmpfs.
- **`filterdiff` is what keeps the loop honest.** Applying whole patches fails
  noisily on files you did not extract; filtering first means every remaining
  failure is real.
- **`patch -F0` is the actual check.** With fuzz disabled and no `--silent`,
  clean output means zero fuzz *and* zero offset; any `Hunk … succeeded at N
  (offset …)` line is the finding.

Then diff the result against the same patch on `main` (release branches usually
carry it under a different `backport-<X.Y>/` directory) — that isolates the
adaptation from the backport. For an API rename the mapping is settled by grepping
both headers: e.g. 6.12's `SPINAND_PAGE_READ_FROM_CACHE_QUADIO_OP(addr, ndummy,
buf, len)` and 6.18+'s `…_1S_4S_4S_OP(addr, ndummy, buf, len, freq)` expand to the
same opcode and bus widths, so only the `freq` argument is lost.

## The whole-series variant, for a kernel version bump

Drop `filterdiff` and extract the *entire* tree — it is 1.6 GB and 5 s from
linux.git, and the tmpfs has room. Then replay in OpenWrt's real order
(`generic-backport` → `generic`/pending → `generic-hack` → `platform`), copying the
`files/` and `files-<X.Y>/` overlays in first because `Kernel/Patch/Default` does:

```sh
git --git-dir=$LINUX_GIT archive v6.12.104 | tar x -C "$SCRATCHPAD/k0"
cp -a target/linux/generic/files/. target/linux/generic/files-6.12/. "$SCRATCHPAD/k0/"
# generic once, then cp -a the result per target and add target/linux/<t>/files*
```

On #24808 this was 629 generic + 1060 platform patches across all 13 targets on
6.12, in about 15 s, and it is the difference between "CI is green" and "zero fuzz
and zero offset on every target, including the ones CI skips".

**Run the replay under `LC_ALL=C`.** The shell glob (and `ls | sort`, which
`PatchDir/Quilt` in `include/quilt.mk` uses) is locale-collated, and en_US.UTF-8
ignores punctuation on the first pass: `895-00a-…` and `895-00b-…` sort *before*
`895-00-…`, which is the reverse of the C order OpenWrt applies. On #24800 that alone
produced four phantom `offset 7 lines` hits in `drivers/net/pse-pd/pse_core.c` — in the
control run too, which is what gave it away. With `LC_ALL=C` the whole 6.18 series
(412 generic + 1976 target patches, 35 target dirs) replays with zero fuzz and zero
offset in ~100 s.

**Always run the control.** Replay the *base* branch's patches against the *old*
tag before reporting an offset. On #24808 `uml/patches-6.12/10{1,2}-*` reported
four `offset -1` hunks against v6.12.104 — and exactly the same four against
v6.12.103 with `main`'s patches, i.e. pre-existing, because uml is the one 6.12
target CI never touches. (Those four are **gone** as of #24929: uml replays clean
on both v6.12.105 and v6.12.107, so it is no longer a standing exception — run the
control anyway.) Prove the detector itself works by applying a *refreshed* patch
against the *old* tag: it must report the offset you expect. See
[[ci-builds-one-subtarget-per-target]].

## Proving a refresh is byte-exact, not merely appliable

`patch -F0` proves the context lines and line numbers are right; it says nothing
about the `@@ … @@ <function>` annotation, which is what `git diff` after
`make target/linux/refresh` would flag. Regenerate instead: replay the series up
to the patch under test, snapshot the files it touches into `a/`, apply it,
snapshot into `b/`, then

```sh
diff -upN --label a/<path> --label b/<path> a/<path> b/<path>
```

and compare with `sed -n '/^--- /,$p' <patch>`. Byte-identical output means the
file is exactly what quilt produces (`include/quilt.mk:173`, `QUILT_DIFF_OPTS="-p"`).
Parse the file/label pairs from the patch's own `--- `/`+++ ` lines and handle
`/dev/null` on either side with an empty file plus the original label — a
new-file or deleted-file hunk otherwise looks like a spurious mismatch.
39/39 changed patches on #24808 came back byte-exact this way.

**Run it over the whole series, not just the changed patches.** Snapshot each patch's own
`--- `/`+++ ` paths before and after applying it inside the replay loop. The `a`/`b` labels are
those two header tokens, and you compare from the patch's first `\n--- ` onward. On
#25553 (6.12.112) this covered all 716 patches on all seven 6.12 targets in **12 s**, and all
were byte-exact. That equals a green `Check Kernel patches` on every target. It also covers a
head whose CI is still queued, and targets the matrix skips. The 6.18 equivalent, measured on
#25551 (.55), covers all 41 targets and 2502 patches in **~45 s** per series. Do replay and
regen in one Python pass: generic once (`cp -a` of the extracted tag), then `cp -al` per target,
deleting each tree after use. Four generic trees plus two pristine tags peaked at 0.72M of the
7.16M inodes.
`patch -d <tree>` resolves a relative `-i` from inside the tree, so give absolute patch paths.
Otherwise every patch fails with "Can't open patch file". Positive control: substitute
`main`'s copy of one patch the PR re-offset. It must come back DIFF on exactly its `@@` line.

## Editing a patch's *payload* (or adding a new one) without a buildroot

Same tree, but driven by quilt so the output is byte-exact refresh output. Copy the
three generic dirs into `patches/` under the subdir names `Quilt/Refresh/Kernel`
expects — `generic-backport/`, `generic/` (= pending), `generic-hack/` — writing each
name into `patches/series` in `LC_ALL=C` order, then `quilt push <the patch>`, edit the
*assembled* source file, and

```sh
QUILT_PATCHES=patches QUILT_DIFF_OPTS="-p" quilt refresh -p ab --no-index --no-timestamps
```

`diff` the regenerated patch against the tree's copy: only the intended hunk and its
`@@ -0,0 +1,N @@` count may change, which is the proof that `make target/linux/refresh`
would be a no-op. `quilt new generic/NNN-tmp.patch` + `quilt add <file>` produces a new
patch's body the same way (prepend the `From:`/`Subject:` header afterwards). Both
edits then compile on the host in seconds — the tree is already configured, so
`make allnoconfig`, `./scripts/config --enable …`, `make olddefconfig`,
`make net/netfilter/xt_FLOWOFFLOAD.o` was ~5 s on #24800. See
[[kernel-driver-compile-check-on-host]] for the `files*` overlay caveat.

## Before chasing a semantic overlap, check the driver is even built

After the replay is clean, the remaining question on a bump is whether an upstream
change to a file OpenWrt also patches conflicts *in meaning*. Intersect
`git diff --name-only <old-tag>..<new-tag>` with the `--- a/` paths of the series,
then throw out everything whose driver no target on that kernel enables — the
`generic/*-<X.Y>/` dirs are shared by every target, so they carry patches for
hardware that series never builds. On 6.12 (openwrt/openwrt#24808, .105) the
largest overlap was `drivers/net/ethernet/mediatek/mtk_eth_soc.c` — eight OpenWrt
patches against two upstream commits — and **no 6.12 target sets
`CONFIG_NET_MEDIATEK_SOC`** (mediatek and ramips are on 6.18), so the whole family
compiles into nothing there.

```sh
grep -rn 'CONFIG_NET_MEDIATEK_SOC' target/linux/generic/config-<X.Y>     target/linux/*/config-<X.Y> target/linux/*/*/config-<X.Y> | grep -v 'is not set'
```

Cheap companion check: a *structural* validator over every changed `.patch` —
each `--- a/…`/`+++ b/…` pair immediately followed by a `@@` header, and each
declared hunk line-count matching the actual `+`/`-`/context lines. A rebase that
deletes a `@@` header makes `patch` silently skip the hunk while CI stays green
(openwrt/openwrt#24800, realtek PSE MAINTAINERS hunk).

See also [[dts-compile-headers-only]], [[quilt-refresh-hunk-header-context]] and
[[backport-check-changed-line-dependencies]].

## When a new backport shifts later patches: enumerate the refresh set first

A patch inserted into `generic/backport-<X.Y>/` re-offsets **every later patch
that touches the same source file**, and "later" spans the target dirs too
(`generic/backport` → `pending` → `hack` → `<target>/patches-<X.Y>`). Enumerate
the set instead of trusting a reviewer's list:

```sh
grep -rl 'drivers/net/phy/realtek/' target/linux/generic/{backport,pending,hack}-6.18/ \
                                     target/linux/*/patches-6.18/
# then: which of those actually touch the *file* the new patch grows?
for f in <hits>; do echo "== $f"; grep '^--- a/' "$f"; done
```

On #24913 that turned 15 files a first reviewer had listed into 21: the four
`realtek/patches-6.18/` patches also modify `realtek_main.c`, while
`realtek/patches-6.18/720-add-rtl-phy.patch` and
`hack-6.12/735-…rtl8261n.patch` touch only `Kconfig`/`Makefile` and correctly
need nothing. Patches applied *before* the insertion point never shift, so a
`781-`/`784-` series ahead of a new `799-` is untouched.

A pending patch that touches `net/core/dev.c` has exactly one follower to refresh in
each series: `hack-<X.Y>/721-net-add-packet-mangeling.patch` is the only other patch in
the tree that modifies that file, and being a `hack-` it always applies last (#24800,
2026-09-15: adding three lines near `dev_fill_forward_path()` moved its `xmit_one()`
hunk 3871 → 3874 on 6.18 and 3688 → 3691 on 6.12). No target patch touches `dev.c` on
either series.

`drivers/net/usb/qmi_wwan.c` has the same shape (#25586, 2026-10-04, openwrt-25.12 at 6.12.108).
On 25.12 the only two patches touching it are `backport-6.12/630-…RG255C` (line 1442, applied
first, so it never shifts) and `hack-6.12/780-usb-net-MeigLink_modem_support.patch`. So any
backported qmi_wwan ID added to the `0x2c7c` `QMI_MATCH_FF_FF_FF` block (lines ~1085–1091) moves
780's second hunk `@@ -1089,6 +1094,7 @@` by one line. `main`'s `23bebd5c32f9` refreshed `hack-6.18/780`
for exactly this. The 25.12 backport left out the 6.12 counterpart, and it got `Check Kernel patches`
red on 41/41 targets while `Build Kernel` stayed green. The quick tell is a backport whose diffstat
lists fewer files than `git show --stat <main-sha>`. Re-checked at 6.12.112 (2026-10-07): the
upstream qmi_wwan.c changes in `.108..112` land at lines 1360/1451, so the 780 hunk numbers are
unchanged, and the refreshed 780 (`-1090,6 +1095,7`) is quilt-exact there, with 41/41 green.

**Trap: a replay loop that resolves the OpenWrt root wrongly reports success.**
`for d in $O/target/linux/...; do [ -d "$d" ] || continue; …` applies nothing
and prints nothing, which is indistinguishable from a clean run. Make the loop
count what it applied, or lean on the positive control (apply the *base*
branch's later patch on top of the new backport and require it to report the
expected `offset N lines`) — that control is what caught it here.

## `cp -al` makes an all-targets replay cheap, and `patch -s` hides the finding

Two corrections to the whole-series recipe above, both from #25055 (45 targets on 6.12,
2909 patches):

**Hard-link the per-target copies.** GNU `patch` writes a temp file and renames it over the
original, so it *breaks* the link instead of writing through it — `cp -al gen_new t_<target>`
is therefore safe, takes about a second instead of copying 1.6 GB, and caps peak `/tmp` use
at one tree plus the deltas. Verified with a three-line control (`cp -al`, patch the copy,
`ls -li`: different inodes, source unchanged). The full 45-target replay then costs **33 s**,
which removes the reason for the `rm -rf`-after-each-target juggling in
[[linux-git-fetch-missing-stable-tag]].

**CORRECTED (#25502, 2026-10-03): hard links are free in bytes, not in inodes.** The
`/tmp` tmpfs charges every hard link against `nr_inodes` (7,158,034 here), and a 6.12 tree
is ~92k entries. Keeping all 45 targets of *two* replays (base and PR, ~80 trees) therefore
dies with `No space left on device` while `df -h` shows 13 % used. Only `df -i` shows the
real limit. Even the harness's own cwd file fails then. Keep at most one replay's target trees
(~45 × 92k ≈ 4.2M), and rebuild the other side one target at a time, deleting each tree after
use.

**Never pass `-s`/`--silent` to `patch` in the replay loop.** `--silent` suppresses
`Hunk #1 succeeded at N (offset -24 lines)` as well as `patching file …`, so a run with
fuzz and offsets comes back indistinguishable from a clean one — an entire 2909-patch replay
can read "perfect" and mean nothing. Run without `-s` and filter `^patching file ` out of the
captured output instead. Beware `out=$(patch … | grep -v …); rc=${PIPESTATUS[0]}`: inside a
command substitution `PIPESTATUS` refers to the *assignment*, so `rc` becomes grep's status
(1 whenever the output was clean) and every patch is reported. Redirect to a file and test
that.

The positive control for this is the same one as always, and it is what exposed the `-s` bug:
apply a patch the PR *refreshed* to the *old* tag and require the expected offset.

## Ready-made scripts (#25601, 2026-10-22)

These scripts implement the recipes above, and in this note's companion
[[kernel-bump-semantic-overlap-audit]]. They are in `out/openwrt/`, parametrised by
`KVER=<X.Y>` (default 6.6).

- **`kernel-bump-replay.py <ow-tree> <pristine-tag-tree> <workdir> <label> --regen [--collect <filelist>] [--keep t1,t2]`**
  replays generic and then every target whose `KERNEL_PATCHVER` matches, in `LC_ALL=C` order, with
  `-F0` and without `-s`. It also runs the `diff -up` byte-exact regen and the hunk-count structural
  check. `--collect` copies the assembled overlap files out per target before each tree is deleted.
- **`kernel-bump-sweep6-mergefile.py`** does the `git merge-file` equivalence check over two `--collect`
  dirs.
- **`kernel-bump-sweep45-payload.py`** runs sweeps 4 and 5.
- **`kernel-bump-sweep1b-functions.py`** maps the function overlap. It reads the collect dir, the
  pristine NEW tree and the overlap file list.

On 24.10 (6.6.157→.159), all 43 targets and 3127 patches took **~42 s** per series, and three
series ran in parallel. Use `git archive <ref> target/linux include scripts` of each OpenWrt
revision as `<ow-tree>`.

## Glob `*`, not `*.patch`: the build applies every file in a patch dir

`scripts/patch-kernel.sh` loops over `${patchdir}/${patchpattern}` with `patchpattern=${3-*}`,
and `PatchDir/Quilt` in `include/quilt.mk` takes `ls | sort`. So a file **without**
`.patch` in `patches-<X.Y>/` or `generic/*-<X.Y>/` is applied, and a `*.patch` replay
silently skips it. Mirror the build with `for p in $dir/*; do [ -f "$p" ] || continue`, and
flag any non-`.patch` file. On main there were none until #25331.

The failure it hides (#25331, 2026-09-30): `git format-patch` was run in the *OpenWrt* repo
instead of a Linux tree. That produced `341-…-gpios`, a patch whose only hunk creates
`target/linux/ath79/patches-6.18/341-…patch`. Under `-p1` it applies cleanly to the kernel
tree, drops a stray file there and changes no kernel source. `Build Kernel` and
`Check Kernel patches` both stay green. Only reading the assembled source file shows the
fix is missing. Tell-tale content: `--- /dev/null` + `+++ b/target/linux/…` +
`@@ -0,0 +1,N @@` with every line of the real patch prefixed by `+`.

**The regeneration script does not model symlink hunks** (#25958, 2026-10-31).
On 25.12, bcm27xx `950-0019-BCM2708-Add-core-Device-Tree-support.patch` creates
`arch/arm64/boot/dts/overlays` as a mode-120000 symlink. `patch` successfully
reports `patching symbolic link ...`, but the script's ordinary-file snapshots
omit that symlink from regenerated output. The base (.112) and PR (.113) controls
both produce this sole DIFF; comparing `.theirs` and `.mine` isolates exactly
the git symlink header/hunk. It does not indicate a refresh defect. All 2,948
other PR patches regenerated byte-exactly (45 targets, 2,949 total patches).
