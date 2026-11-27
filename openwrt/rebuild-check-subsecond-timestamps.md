---
name: rebuild-check-subsecond-timestamps
type: subsystem
description: on main since 2026-09-22 `timestamp.pl -n` decides through `find -newer` (strict, nanoseconds) where 24.10/25.12 compare whole seconds; CI's prebuilt-tools `ext-tools.sh --refresh` must therefore stamp at or after the checkout's sub-second mtimes; a changed tool still rebuilds through the content-hashed `.prepared` name; plus the Actions-API recipe for "Build tools" step timings and a 3-second local reproduction
learned: openwrt/openwrt#25626, 2026-10-06
verified: grep -n 'any_newer\|Time::HiRes' scripts/timestamp.pl (main: both; git show upstream/openwrt-25.12:scripts/timestamp.pl: neither); sed -n 15p include/depends.mk; sed -n 38p include/host-build.mk
---

**What makes the decision.**
- `rdep` ([include/depends.mk:36]) and the subdir stamp ([include/subdir.mk:114])
  both call `timestamp.pl -n <stamp> <paths>`.
- Since b5c4b58764 that mode runs `find … -newer <stamp> -print -quit`, unless
  `-follow`, `-p`, `-t` or `-F` is given. The comparison is GNU find's: strict, at
  nanosecond precision.
- A file with exactly the stamp's mtime counts as older, so the build skips the
  work. A tie is always safe.
- The other modes go through `stat` with Time::HiRes (3cf47c5c17).
- `openwrt-24.10` and `openwrt-25.12` have neither commit (checked 2026-10-06) and
  still compare whole seconds there. A "same second" race exists on `main` only.

**Prebuilt tools in CI.**
- The shared workflows symlink `build_dir/host` and `staging_dir/host` to
  `/prebuilt_tools/...` inside the tools container.
- They then run the checkout's own `./scripts/ext-tools.sh --refresh`: in
  `reusable_check-kernel-patches.yml` and twice in `reusable_build.yml`. Those are
  the script's only callers.
- The refresh stamps every *empty* file there, so the stamps must not be older than
  the freshly checked-out `tools/` sources. `tools/` is the last directory git
  writes.
- Up to 6538d5c9d4 (#25626) the refresh used `touch -t` with whole seconds. Check
  Kernel patches jobs, where only a `chown` separates checkout and refresh, then
  rebuilt all host tools about 3 times in 4.
- Build Kernel jobs did not: four feed checkouts and a ccache download come before
  their refresh, so it lands in a later second.
- **Correctness for a PR that edits a tool never depended on mtimes.** With
  `CONFIG_AUTOREMOVE=y`, which CI sets, `HOST_STAMP_PREPARED` embeds
  `find_md5_reproducible` (a content hash) of the tool's directory. The edited tool
  gets a stamp name that doesn't exist and is rebuilt.

**Measuring it.**
- The "Build tools" step time per job comes from
  `gh api "repos/openwrt/openwrt/actions/runs/<id>/jobs?per_page=100&filter=latest" --paginate --slurp`:
  `completed_at - started_at` of the step named `Build tools`.
- Use `actions/workflows/kernel.yml/runs?status=completed&created=A..B` to pick
  runs. Many have zero matrix jobs, so skip those.
- Healthy: 5–14 s. A full host-tools rebuild: 600–1030 s.

**Reproducing locally (3 s).**
1. Make a fake tree with `build_dir/host` and `staging_dir/host` as symlinks.
2. Sleep to fraction .3 of a second and write `tools/foo/Makefile`.
3. `sleep 0.2`, then run the script's `--refresh`.
4. Run `perl scripts/timestamp.pl <DEP_FINDPARAMS> -n <stamp> tools/foo`: rc 1 means
   rebuild.

**CI coverage.** No workflow path filter covers `scripts/**`. To exercise a
`scripts/ext-tools.sh` change on a PR, it needs a `ci:kernel:<target>:<subtarget>`
label (`label-kernel.yml`). See [[ci-builds-one-subtarget-per-target]].
