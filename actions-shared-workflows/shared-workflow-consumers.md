---
name: shared-workflow-consumers
type: subsystem
description: openwrt.git main, 25.12, 24.10 and 23.05 all call kernel.yml@main (22.03 uses none), so reusable_build changes hit 5.15/6.6/6.12/6.18 kernels and release toolchains
learned: openwrt/actions-shared-workflows#138, 2026-10-13
verified: for b in main openwrt-25.12 openwrt-24.10 openwrt-23.05 openwrt-22.03; do git -C <openwrt> show github/$b:.github/workflows/kernel.yml | grep -n actions-shared-workflows; done
---

The OpenWrt branches that consume this repository all pin `@main`. A change
to `reusable_build.yml` therefore lands at once on:
- main: 6.12/6.18 kernels, snapshot toolchains
- openwrt-25.12 and openwrt-24.10: 6.12 and 6.6
- openwrt-23.05: 5.15

openwrt-22.03 (5.10) has no reference to the shared workflows.

On a release branch, "Parse toolchain path" picks `releases/<latest vNN.NN tag>`.
The downloaded toolchain or SDK there is fixed until the next point release, and
its gcc still embeds `rNNNNN-<sha>` (see [[toolchain-version-text-hash]]).

Which `reusable_build.yml` inputs each caller sets matters when judging the
step order. In `kernel.yml` and `label-kernel.yml`, "Build DTBs" runs after
Build Kernel and Kmods and is the last kernel-touching step. `packages.yml` and
`label-target.yml` set `build_full`, which builds the out-of-tree kmods. Re-grep
`uses: ./.github/workflows/reusable_build.yml` before relying on this.

Actions job logs of this repository return HTTP 403 ("Must have admin
rights") to the review token, so `gh run view --log-failed` is not an option.
