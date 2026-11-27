---
name: kernel-patch-dir-numbering-and-headers
type: false-positive
description: three measurable conventions for kernel-patch commits — a duplicated three-digit prefix is almost always a multi-part series, the formality bot's "missing git header" warning must be counted per directory before it is repeated, and `generic:` is a legitimate subject prefix for a commit that also carries target patch refreshes
learned: openwrt/openwrt#24924, 2026-08-27; extended #24913, 2026-08-29; #24996, 2026-09-11; #25102, 2026-09-12
verified: ls target/linux/generic/backport-6.18/ | sed -E 's/^([0-9]{3}(-[0-9]{2})?)-.*/\1/' | sort | uniq -d   # then open each group; it over-reports on 785-v7.0-01.. and 895-00/00a/00b
---

Two checks that turn "this patch is numbered oddly" and the bot's patch-header
warning into countable statements instead of impressions.

**A duplicated three-digit prefix means a series, never two subjects.** In
`target/linux/generic/backport-6.18/` (152 files) 18 prefixes repeat, and every
one is a multi-part backport sharing a number — `700-01..07` cake, `701-01..02`
cake, `703-01..02` phylink, `705-01..02` motorcomm, `730-10/11` mxl-gpy,
`781-01..06` mxl862xx, `784-06/07` realtek, `785-v7.0-01..11` phy bindings. So a
new *single* patch landing on an existing series' number is a real anomaly worth
a style note, while a `NNN-MM-` file sharing `NNN` with its siblings is simply
the convention. Run the `verified:` command and look at what each duplicate
group actually contains before saying anything.

Exceptions keep turning up, so "two singles on one number" is a style note,
never a finding. Census on `main` 2026-09-11 of *unrelated* singles sharing a
prefix (excluding real `NNN-SS-` series): `backport-6.12` — `626`, `630`, `650`,
`784-02`, `784-03`; `backport-6.18` — `436` (two spinand vendor patches);
`pending-6.18` — `804`. Recompute rather than quoting; the regex
`s/^([0-9]{3}(-[0-9]{2})?)-.*/\1/ | sort | uniq -d` over-reports on
`785-v7.0-01..11` and `895-00/00a/00b`, so open each group.

When the collision is with a *misfiled* patch the better fix is renumbering the
old one: `target/linux/generic/PATCHES.md` is the authority (4xx MTD, 5xx
filesystem, 6xx generic network, 7xx network/PHY, 8xx other drivers) and it also
documents the apply order backport → pending → hack → target. **This is settled
for physmap:** #24996 (Hauke, 2026-09-02) moved `799-v7.0-mtd-physmap-core-…` to
`440-` in both `backport-6.12` and `backport-6.18`. Do not re-propose it, and do
not re-raise the `799` collision — the remaining `799-v7.2-net-phy-realtek-…`
owns the number correctly.

**How to prove a renumber is a no-op**, which is the only question a renumber
PR raises: replay the whole generic series twice over the pinned tarball — once
in the PR's order, once with the file renamed back — with `patch -p1 -F0`, then
`diff -rq` the two trees. Byte-identical settles it, and it costs ~2 min for
both kernel series (see [[kernel-patch-apply-check-without-buildroot]] for the
replay loop). Done for #24996 on 6.12.107 and 6.18.44: zero fuzz, zero offset,
identical trees. The cheap pre-check first: `grep -rl <file-basename>` over
`target/linux/generic/` and `target/linux/*/patches-<X.Y>/` — if nothing between
the old and new number touches the patched file, the replay is a formality.

Note the sort order that decides where quilt puts it: `781-01-…` sorts *before*
`781-v7.1-…`, so an unrelated patch given an in-use number lands in the middle
of the series it is not part of.

**"Put it next to its siblings" is an argument about the branch that has the
siblings.** The release branch's `backport-*` dirs are far emptier than `main`'s,
so a slot that looks crowded on `main` is often the only file in its band on
`openwrt-NN.NN`. Census 2026-09-12: `openwrt-25.12`'s `backport-6.12` holds 268
files and its **entire 9xx band is one file**, `900-v6.14-driver-core-add-a-faux-bus-…`
— `main`'s `902`–`909` msi-lib/MSI-parent and `910`–`933` crypto-testmgr series
were never backported there. Before repeating a numbering nit on a backport PR,
`git ls-tree --name-only upstream/openwrt-NN.NN <dir>/` and check whether the
"neighbours" exist on that branch at all. And when nothing else in the tree
patches the same source file (`grep -rl` first), the number is pure bookkeeping
and the nit is not worth a second comment — cf. #25102, where it was raised
twice and the author ended up asking the maintainer to pick.

The `vX.Y-` element is the upstream release the commit first appeared in —
settle it with `git --git-dir=$HARNESS/linux.git tag --contains <sha>` and take
the first `vN.M` — but the directory is **not** sorted by it (`784-` is v6.19,
after `781-`'s v7.2), so an out-of-order version is not a finding.

**The formality bot's "Missing required Git header parameters" warning needs a
per-directory count.** It fires whenever a patch lacks the
`From <hash> Mon Sep 17 00:00:00 2001` line, even when `From:` / `Date:` /
`Subject:` are all present. Measured:

```sh
d=target/linux/generic/pending-6.18
for f in $d/*.patch; do head -1 "$f"; done | cut -c1-6 | sort | uniq -c
```

- `target/linux/generic/pending-6.18/` — 187 files: 112 full `git am` header,
  **75 the abbreviated `From:` form**. The warning is soft here.
- `target/linux/octeon/patches-6.18/` — 12 files: **0** full header, 5
  abbreviated, 6 with no header at all (they start straight at `--- a/`). The
  warning is a plain false positive, and it also fires on pre-existing files a
  PR only touched to refresh hunk numbers.

Re-measured 2026-08-29 (the counts drift, so re-run rather than quoting these):
`pending-6.12` 91/164, `pending-6.18` 110/186 — soft; `realtek/patches-6.18`
92/97 — the warning is **real** there; `backport-6.12` 405/411 and
`backport-6.18` **152/152** — so a new `backport-*` patch must carry the full
`From <sha> Mon Sep 17 …` header, and one that does is following convention
exactly. Separately, prove the PR did not *cause* the warning: count added and
removed `From:`/`Date:`/`Subject:`/`Signed-off-by:` lines per flagged file with
`git diff upstream/main...HEAD -- <file> | grep -cE '^[+-](From|Date|Subject|Signed-off-by)'`.
Zero means the file was only re-offset and the warning is pre-existing.

Same warning, opposite verdicts — same shape as the `uboot-mediatek` vs
`arm-trusted-firmware-mediatek` split the skill already names. Count first.

See also [[kernel-patch-apply-check-without-buildroot]] for proving a refresh is
exact, and [[nvmem-fixed-layout-is-a-layout-driver]].

**Subject prefix: `generic:` is fine for a commit that also refreshes target
patches.** A commit that adds a `generic/backport-*` patch necessarily drags the
shifted `target/linux/<t>/patches-*/` files along, and "the subject says
`generic:` but it touches a target dir" is a tempting nit. Measured over two
years of `main`, commits touching `target/linux/generic/` **and**
`target/linux/<t>/patches*` and nothing else: **118 `kernel:`** (nearly all of
them whole-kernel version bumps, which touch everything anyway) and **33
`generic:`**. The closest analogue is `21f3bf350d ("generic: net: phy: realtek:
select rtl826x phy patch table by chip version")`, which touches
`generic/pending-6.18/742-*` plus four `realtek/patches-6.18/` files. Do not ask
for `kernel:`.

```sh
git log --since='2 years ago' --format='%H\x01%s' --name-only upstream/main   # then bucket by prefix
```

**b4-format header trips the warning too** (#25347, 2026-09-26): a pending patch
imported with `b4 am` starts `From git@z Thu Jan  1 00:00:00 1970` (plus full
`From:`/`Date:`/`Subject:`/`Message-Id:`) and the bot flags it as "missing Git
header". On a backport, first `diff` the header against `main`'s copy — if it is
byte-identical the warning is inherited, not introduced. Count for
`openwrt-25.12:target/linux/rockchip/patches-6.12/`: 22 of ~260 files have no
header at all (start at `--- a/arch`), so the warning is soft there.
