---
name: ci-builds-one-subtarget-per-target
type: tooling
description: When a PR touches anything outside `target/linux/<t>/`, the kernel CI collapses to one subtarget per affected target — the alphabetically first — and it builds kernel+packages, never device images, so "CI is green" can mean the changed subtarget was never compiled
learned: openwrt/openwrt#24437, 2026-08-20; kernel-bump section from #24808, 2026-08-22; kernel-version selection from #24924, 2026-08-27; all-kmods section from #23455, 2026-08-30; build-pr-profile section from #25350, 2026-09-30; #25586, 2026-10-04; out-of-tree kmod scope + package-job ALL_KMODS correction from #25228, 2026-10-15
verified: gh pr checks <PR> | grep 'Build Kernel with external toolchain' — compare the subtargets listed against the ones the diff touches
---

`.github/workflows/kernel.yml` calls
`openwrt/actions-shared-workflows/.github/workflows/kernel.yml`, whose `Set targets`
step does:

```sh
TARGETS_SUBTARGETS="$(echo "$ALL_TARGETS" | sort -u -t '/' -k1   | cut -d ' ' -f 1)"  # every subtarget
TARGETS="$(          echo "$ALL_TARGETS" | sort -u -t '/' -k1,1 | cut -d ' ' -f 1)"  # first subtarget per target
# for a pull_request, if any changed file is NOT under target/linux/<t>/ (or generic is touched):
TARGETS_SUBTARGETS=$TARGETS
```

So a PR that also touches `package/`, `scripts/` or `include/` — which most
device-support PRs do — gets exactly one subtarget per affected target, chosen by
`sort`, not by what the diff changes. On #24437 the diff touched
`ipq806x/generic`, `mvebu/cortexa9`, `qualcommax/ipq807x`+`ipq50xx` and
`mediatek/filogic`, and CI built `ipq806x/`**`chromium`**, `mvebu/`**`cortexa53`**,
`qualcommax/`**`ipq50xx`** and `mediatek/filogic` — two of four were the wrong
subtarget.

## But the kernel job *does* build every kmod, with `-Werror`

Added on #23455, because the obvious-looking inference is wrong. A driver whose
config symbol is `# CONFIG_FOO is not set` in `target/linux/generic/config-<X.Y>`,
that no target config enables and that no device selects, still **is** compiled by
every `Build Kernel with external toolchain` job. `kernel.yml` passes
`build_all_kmods: true` to `reusable_build.yml`, which writes

```
CONFIG_KERNEL_WERROR=y      # unconditional
CONFIG_ALL_KMODS=y          # if inputs.build_all_kmods
```

before `make target/compile` and `make package/linux/compile`. So any driver
reachable through a `KernelPackage` in `package/kernel/linux/modules/*.mk` is
built on every target in the matrix, with warnings fatal. On #23455 that meant
`kmod-leds-st1202` was compiled by all 48 jobs on both 6.12 and 6.18 despite
`CONFIG_LEDS_ST1202` being unset everywhere in the tree.

Never write "no target enables this symbol, so CI never compiles it" without
checking for a `KernelPackage` first — that sentence is only true for code with no
kmod. CORRECTED (#25228, 2026-10-15): the *package* jobs (malta/be + x86/64) **do** set
`ALL_KMODS`. `packages.yml` passes `build_all_kmods`, `build_all_modules` and
`build_full`, and has done since 8637beb.

"Every kmod" in the *kernel* job means the in-tree ones only. Its compile step is
`make package/linux/compile`, i.e. `package/kernel/linux/modules/*.mk`. Its
`Check packages` step only does `package/<pkg>/download` + `check`. So an
**out-of-tree kmod package** (`package/kernel/ntfs`, `mt76`, `lantiq/*`, …) is compiled
only by the two package jobs, both 6.18 on main, and never on a 6.12 target (at91, imx,
tegra as of 2026-10-15). See [[ntfs-kmod-bump-checks]].

Fetch the caller's inputs with
`gh api repos/openwrt/actions-shared-workflows/contents/.github/workflows/kernel.yml -q .content | base64 -d | grep -A15 reusable_build`.
See [[kernel-driver-compile-check-on-host]] for the case where there genuinely is
no coverage.

The job is also *Build Kernel* + core packages: no device image is produced. Image
recipes, `Build/*` pipelines, header-mangling scripts in `scripts/`, and packages
reachable only through a device's `DEVICE_PACKAGES` (a bootloader package, for
instance) are not exercised at all. `Build target from defined label` — the job that
would build images — only runs when a maintainer applies the label, and shows as
`skipping` otherwise.

Concretely, the *package* jobs in a PR run are fixed and unrelated to the target under
review: on #24600 (mediatek/filogic) the run was "Build all core packages for selected
target" on **malta/be** and **x86/64**, alongside "Build **Kernel** with external
toolchain (mediatek, filogic)". So a `package/boot/uboot-*` patch — the largest and
riskiest file in most new-device PRs — is compiled by nothing in the run, on any target.
`gh api .../actions/jobs/<id>/logs` is 403 without admin rights, so the job *names* are
the evidence available; [[uboot-defconfig-verify-without-toolchain]] is how to cover the
gap yourself.

Consequence for a review: a green run is real evidence about kernel config and patch
application, and no evidence at all that a new device's images build. Say which
subtargets actually ran instead of writing "CI is green".

## The kernel-version-bump shape is different — and better

A bump that touches only `target/linux/**` (generic patch dirs plus
`kernel-<X.Y>`) still collapses to one subtarget per affected target, but the run
also includes a **`Check Kernel patches (<target>, <subtarget>)`** job for each of
them, and that job is worth trusting: `reusable_check-kernel-patches.yml` in
`openwrt/actions-shared-workflows` runs `make target/linux/refresh V=s` and then
`git diff --name-only --exit-code`. Green therefore means the patches in the
selected subtarget's series are byte-identical to what quilt regenerates — fuzz,
offsets and `@@` annotations included — not merely that they applied.

Fetch the workflow with
`gh api repos/openwrt/actions-shared-workflows/contents/.github/workflows/reusable_check-kernel-patches.yml -q .content | tr -d '\n' | base64 -d`;
the local repo only has the thin caller in `.github/workflows/kernel.yml`.

**Counter-example, so do not trust it blindly on a *testing*-kernel target.** On #24800
(2026-09-02) `target/linux/bcm27xx/patches-6.18/0020-BCM2708-Add-core-Device-Tree-support.patch`
kept a pre-bump hunk header for `arch/arm64/boot/dts/broadcom/bcm2712.dtsi` from the
6.18.45 commit onward (`@@ -672,9 +617,14 @@`, must be `-670,9 +615,14` after
`d90599a42f6c` removes two lines at 651), and
`Check Kernel patches (bcm27xx, bcm2708, 6.18)` was **green at four consecutive heads**.
That a refresh would rewrite it is not a guess: `quilt push` + `QUILT_DIFF_OPTS="-p"
quilt refresh -p ab --no-index --no-timestamps` (the invocation from
[include/quilt.mk:173]) on the v6.18.49 file emits the corrected header, and base `main`
replays 100 % clean at its own pinned tag, so the tree does not tolerate staleness
generally. Whatever the reason (the `testing` input reaching `refresh` is the obvious
suspect), a `patch -F0` replay found it and the CI job did not.

What it still does not cover is any target excluded from the matrix. On #24808
(6.12.104) the run had 12 `Build Kernel` + 12 `Check Kernel patches` jobs for the
13 targets on 6.12 — **uml was absent from both**, and uml's patches turned out to
carry four pre-existing `offset -1` hunks on `main` as a result. Enumerate the
matrix (`gh pr checks <PR> | grep -oE 'Check Kernel patches \([a-z0-9]+, [a-z0-9]+\)' | sort -u`)
against the targets the diff actually affects before calling the coverage
complete, and note that `gh pr checks | head -40` truncates: count with `wc -l`
first. [[kernel-patch-apply-check-without-buildroot]] is how to cover the gap.

The same gap exists on 6.18. On #25551 (6.18.55, 2026-10-04) the run had 39 `Check Kernel
patches` and 39 `Build Kernel` jobs for the 41 targets on 6.18 (38 stable plus 3 testing).
**uml** and **econet** were the two missing.

**`FEATURES:=… source-only …` removes a target from the matrix entirely.**
[scripts/dump-target-info.pl:37](scripts/dump-target-info.pl#L37) (and :129) skip any
target whose features contain `broken` or `source-only`, and the workflow builds its
matrix from that script — so such a target gets **no `Build Kernel` job and no `Check
Kernel patches` job**, on any kernel version. Measured on #24800 (2026-09-11): the run
had 37 targets and **econet was in neither list**, which is why
`econet/patches-6.18/043-02-…Move-Airoha-driver…` carried a stale hunk header
(`offset 9` at main's own pinned tag) from `43073ac09b` — which copied it over from
airoha without re-refreshing it — until the 6.18.51 bump in that same PR happened to
refresh it a week later. Nothing in CI was ever going to catch it; only a
`patch -F0` replay or the author's `update_kernel.sh` run could. econet is currently
the *only* `source-only`/`broken` target in the tree, and it is on 6.18:

```sh
grep -l 'source-only\|broken' target/linux/*/Makefile
```

## The matrix also filters by *kernel version*, from the changed paths

Added on #24924. `Set targets` derives the versions to build by grepping the changed
**file paths**, not the targets:

```sh
AFFECTED_KERNEL_VERSIONS_LIST="$(echo $CHANGED_FILES |
  grep -oP "(patches|backport|hack|pending|files|kernel|config)-[0-9]+\.[0-9]+" |
  sed -E 's/(patches|backport|hack|pending|files|kernel|config)-//' | sort -u)"
```

and then, per target, emits **two independent** matrix entries:

- the **stable** job if `AFFECTED_KERNEL_VERSIONS` contains that target's
  `KERNEL_PATCHVER` — *or* if the list came out empty (the fallback for a diff with no
  versioned path at all);
- the **testing** job if the list contains its `KERNEL_TESTING_PATCHVER`. This branch has
  **no empty-list fallback**, so it fires only on an explicit version match.

The consequence is unintuitive and easy to misread as full coverage: a PR that touches
only `*-6.18/` directories produces `AFFECTED=6.18`, so a target whose stable kernel is
6.12 and whose testing kernel is 6.18 is built **only against 6.18**, and a target that is
6.12-only is not built at all. Measured on #24924 round 1 (`backport-6.18` +
`pending-6.18` + `octeon/patches-6.18` only): the jobs were `(lantiq, xrx200, 6.18)`,
`(bcm53xx, generic, 6.18)`, `(bcm47xx, generic, 6.18)`, `(bcm27xx, bcm2708, 6.18)`,
`(loongarch64, generic, 6.18)` — every one a `KERNEL_PATCHVER:=6.12` target built on its
testing kernel — while at91, bcm4908, bmips, imx and ipq806x had no job of any kind. Not
one 6.12 kernel was compiled, `Check Kernel patches` included.

So the version in a job name is the kernel being built, not a decoration: read it before
concluding a patch was compile-tested.

```sh
gh api "repos/$REPO/actions/runs/<id>/jobs?per_page=100" --paginate --slurp |
  python3 -c "import json,sys;[print(j['conclusion'],'|',j['name']) for p in json.load(sys.stdin) for j in p['jobs']]"
```

This is also the check for the reverse mistake — a fix added to one series' patch dir when
the bug is live on the other. See [[nvmem-fixed-layout-is-a-layout-driver]] for the case
that surfaced it, and note that `target/linux/generic/**` in the diff is separately what
collapses the run to one subtarget per target (the condition at the top of this note).

The shared workflow is not in the checkout and not a mounted sibling; fetch it with
`gh api repos/openwrt/actions-shared-workflows/contents/.github/workflows/kernel.yml -q .content | base64 -d`.

## Reading a red `Check Kernel patches` without log access

Measured on #25586 (2026-10-04). A real refresh mismatch looks like this in the job's step list:
step 9 `Refresh Kernel patches` is success, step 10 `Validate Refreshed Kernel Patches` is
**failure**, and step 11 `Upload Refreshed Patches` is success. The uploaded artifact is named
`<target>-<subtarget>-refreshed`. `gh api "repos/openwrt/openwrt/actions/runs/<id>/artifacts?per_page=100"`
lists it with `size_in_bytes`. Downloading the zip needs the `actions` scope (403 with this
token), so the content is not readable. The sizes still help: one identical size on every target
(1467 B × 41 there) means a single *generic* patch was rewritten, not per-target drift. Reproduce
it locally with a quilt refresh ([[kernel-patch-apply-check-without-buildroot]]).

## Telling an infrastructure failure from a real one without log access

`gh run view --log-failed` is 403 without admin rights, but the job's step list is not:
`gh api repos/openwrt/openwrt/actions/jobs/<job-id> -q '.steps[] | "\(.number) \(.conclusion) \(.name)"'`.
The job id is the last path element of the URL `gh pr checks` prints. If the failing step is
`Download external toolchain/sdk` (step 19) and `Build tools`/`Build Kernel` show
`skipped`, nothing was compiled and the red check says nothing about the PR (#25179,
2026-09-27, `bcm53xx, generic`). `check-runs/<id>/annotations` then only shows
`Process completed with exit code 1`.

When the failing step is a real compile step (e.g. `Build Kernel Kmods`), the step list
can't clear the PR. Look at *the same job name* in other PRs' `kernel.yml` runs from the
same window instead:
`gh api "repos/openwrt/openwrt/actions/workflows/kernel.yml/runs?per_page=100&created=A..B"`,
then `runs/<id>/jobs` for each. If unrelated main-based PRs fail that job at the same step
while openwrt-NN.NN PRs pass it, main broke it. Also check the PR's previous head's run, and
whether the suspect main commit is in the new base but not the old one. On #25331
(2026-09-30) that cleared `apm821xx/nand` + `qoriq/generic` Kmods failures: they failed
identically on `adjust-max-order` and `be550-v1`, and the previous head, based before
`c375123b3b`, had passed.

The tightest control is the **`push` run of the PR's base commit**, because every merge to
`main` gets one. Take the base from `gh api repos/openwrt/openwrt/commits/<head> -q
'.parents[0].sha'` and find the run whose `head_sha` matches. That run builds the same tree
minus the PR. On #25587 (2026-10-04), the core-packages x86/64 `Build everything` step
(workflow id 31868773) failed on the PR at 04:29–04:48. The base commit's push run passed the
same step at 04:10–04:32, so `main` was cleared, leaving the PR or a flake. A neighbouring
failure from a PR that edits `include/*.mk` is no control.

The base commit does not always have a push run. On #25748, `runs?head_sha=` for base
244d2f67a5 returned nothing, because a push of several commits runs only its tip. The
packages.yml `Build everything` step also flakes per run. Between 2026-10-09 and 2026-10-10:
- the x86/64 step failed on four unrelated PRs (kconfig, airoha DTSO, base-files, dsa-qca8k);
- the malta/be step failed on two PRs and on the main push of ea3d1aeb5d;
- every other main push run passed.

So list the workflow's runs for the day (`actions/workflows/31868773/runs?created=A..B`) and
read each failed job's step list. A sibling arch passing on the same PR also counts as
evidence, because it builds the same package set, `-selinux` variants included.

## `build-pr-profile` is green without building anything

Added on #25350 (2026-09-30). `.github/workflows/build-pr-profile.yml` calls the
shared `build-pr-profile.yml`, whose first step greps the **PR description** for
`build <target>/<subtarget>/<profile>` (e.g.
`build mediatek/filogic/jiorouter_ax3000-jidu6700`). Without that line every later
step is `skipped` and the job still reports **pass**. So a green
`build-pr-profile / check-and-build` is not evidence that a device image was built.
Confirm with
`gh api repos/openwrt/openwrt/actions/jobs/<id> -q '.steps[] | "\(.number) \(.conclusion) \(.name)"'`:
step 7 `Build target` should be `success`, not `skipped`. When the line is present,
it does a full `make` of that one profile, which is the only PR-triggered job that
builds device images.
