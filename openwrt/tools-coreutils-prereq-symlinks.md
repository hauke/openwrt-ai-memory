---
name: tools-coreutils-prereq-symlinks
type: subsystem
description: how staging_dir/host/bin's coreutils prereq symlinks behave — tools/coreutils is built only on non-Linux hosts on 24.10, prereq accepts any relative symlink, and rebuild_check runs Host/Uninstall at the start of every rebuild, so an uninstall that deletes a prereq tool races parallel tool builds
learned: openwrt/openwrt#25363 (24.10 backport of #16522 coreutils commits), 2026-09-26
verified: grep -n coreutils tools/Makefile on openwrt-24.10; git show upstream/openwrt-24.10:include/prereq.mk (SetupHostCommand l.109-116); include/subdir.mk rebuild_check l.53-58; include/host-build.mk host-clean-build l.211-213
---

- **Who builds it.** On `openwrt-24.10`, `tools/coreutils` enters `tools-y` only inside
  `ifneq ($(HOST_OS),Linux)` in `tools/Makefile`. So any `tools/coreutils` change there is
  macOS/BSD-only, and Linux hosts are untouched. `main` also builds it for
  `CONFIG_SDK`/`CONFIG_BUILD_ALL_HOST_TOOLS` since `f7fd8303be`, and its dependency lines
  live in `ifneq ($(filter coreutils,$(tools-y)),)`. On 24.10 that block is equivalent to
  the `HOST_OS` one.
- **Prereq accepts relative links.** `SetupHostCommand` in `include/prereq.mk` treats a
  staging symlink as satisfied when it is a regular file, points at the found binary, or is
  *any relative* symlink (`*" -> "[!/]*`, since `3210aa8e0a`). A tool that replaces a prereq
  link with `gcp`/`ginstall` relative links therefore survives the next prereq run, even
  without `f197b5827a`/`660e398f92`.
- **Uninstall runs early.** `rebuild_check` in `include/subdir.mk` calls `clean-build` →
  `host-clean-build` → `Host/Uninstall` at the start of a rebuild, not only on
  `make …/clean`. An uninstall that removes `staging_dir/host/bin/install` (24.10 before
  #25363) therefore races every tool installing in parallel. The symptom is
  `install: No such file or directory` in random tools on macOS CI.
- **CI.** The "Build host tools … macos latest" job really builds these, so green there is
  meaningful. See [[tools-host-bump-scope-and-checks]].
