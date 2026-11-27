---
name: rpcd-bump-checks
type: subsystem
description: rpcd bumps — hash reproduces from repos/rpcd; cross-build needs CMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY (host libcrypt otherwise); struct rpc_session is plugin-header but used by no plugin outside rpcd; since d99f703 the uci delta dir is uci-<random>, so packages' strongswan migrate script (writes uci-<SID>) silently fails
learned: openwrt/openwrt#25587, 2026-10-04; release-branch facts on #25608, 2026-10-06
verified: git -C harness/repos/rpcd log --oneline <old-pin>..<new-pin>; gh api -X GET search/code -f q='"rpcd/uci-" org:openwrt' -q '.items[] | .repository.full_name + " " + .path'; for 25.12: gh api repos/openwrt/packages/tarball/openwrt-25.12 | tar xz && rg 'rpcd/uci-'
---

`package/system/rpcd` pins `$(PROJECT_GIT)/project/rpcd.git`, which is the sibling
checkout `harness/repos/rpcd`. The GitHub mirror `openwrt/rpcd` is the one to compare
against if the local checkout lags. Bump bodies list `<12-char sha> <subject>`, and
`PKG_RELEASE:=1` is never touched.

**Hash.** The rawgit recipe in [[pkg-mirror-hash-reproducible]], run with
`SUB=rpcd-<date>~<sha8>`, reproduced `c07273d6…` (a6c6b63b, 2026-09-25) and `01eed566…`
(d99f703e, 2026-10-04).

**Compile check.** This is [[openwrt-cross-gcc-staging-dir-smoke-build]] with cmake. The
clone's aarch64 staging dir has libubox, libubus, libuci, libucode and json-c, but no
`iwinfo.h`, so pass `-DIWINFO_SUPPORT=OFF`. Without
`-DCMAKE_FIND_ROOT_PATH="$fs;$TC" -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY`,
`FIND_LIBRARY(crypt)` picks up the host `/usr/lib/libcrypt.so`, and the link fails with
"file in wrong format". The objects compile under rpcd's own `-Wall -Werror` either way. For a
host build and a runtime harness, see the rpcd memory's `rpcd-sandbox-build-and-runtime-test`.

**Plugin ABI.** `include/rpcd/{plugin,session}.h` are installed for plugins
(`InstallDev`). The plugin contract is `struct rpc_daemon_ops`. A GitHub code search
of the openwrt org (2026-10-04) for `struct rpc_session`, `session_create_cb` and
`session_destroy_cb` finds them only inside rpcd. So a change to the layout of
`struct rpc_session` (d99f703 added `dirname` after `id`) reaches no external plugin.

**Runtime path layout changed in d99f703** (rpcd 2026-10-03, openwrt/rpcd#43).
`/var/run/rpcd/uci-<x>` and `sessions/<x>` now use a random per-session `dirname`, not the
SID. A session thawed from a file written by an older rpcd keeps `dirname == SID`. I tested
this with a host build: an old→new SIGHUP reload kept the staged deltas, a fresh session's
SID appeared in no file name, and `session destroy` purged only `uci-<dirname>`.

The one external writer found is packages master
`net/strongswan/files/usr/libexec/strongswan/migrate-ipsec-to-swanctl`. It runs
`mkdir`/`mv` into `/tmp/run/rpcd/uci-${session}`, called from luci-app-strongswan-swanctl's
`swanctl.js` with `L.env.sessionid`. Against the new rpcd, for a fresh session:
- its staged `ipsec` delta is invisible to `uci changes` and `uci get`;
- the SID-named directory outlives `session destroy` until a cold start.

The ubus-API rewrite was openwrt/packages#30686 (still open on 2026-10-06). Before judging a
later rpcd PR, check whether the script still writes `rpcd/uci-`. On packages
`openwrt-25.12` the script does not exist at all: there is no `net/strongswan/files/usr/libexec/`.
luci 25.12's swanctl app has no migrate call either. A grep of both branch tarballs for
`rpcd/uci-|run/rpcd|rpcd/sessions` found nothing (2026-10-06, #25608). Code search cannot
show this, see [[github-code-search-default-branch-only]].

**Release branches.** The two branches take rpcd fixes differently.
- 25.12 is a plain pin and takes `main`'s bump commits by cherry-pick. #25608 picked
  `34aa4c81ec` and `09538fccfc` to reach `d99f703e`.
- 24.10 pins `bba95191` plus a local series `package/system/rpcd/patches/0001…0011`; the
  last of these is the `e37ed9d` symlink fix. d99f703 applies with `patch -F0` on top of
  all 11, with only offsets (−4 in `session.c`), so it would become `0012-`.

luci-base's `"/*": [ "list" ]` file grant, which made the token leak reachable, is present
on luci master, 25.12 and 24.10.

**Upgrade path on 25.12.** `default_postinst` does not restart rpcd, so the old daemon keeps
running after `apk upgrade` until the next SIGHUP, which every LuCI and `rpcd-mod-*`
postinst sends. `exec_self()` then re-execs the binary found by
`rpc_exec_lookup(argv[0])`, which is the new `/sbin/rpcd`, and that binary thaws the
SID-named files.

**a6c6b63 (`default:` in the ucode status switch)** guards against ucode's debugger
`STATUS_BREAK`. That value comes from ucode `a5b5925b`/`c2476472` and is in neither the
25.12 pin (`85922056`) nor `main`'s (`b885dd0f`) as of 2026-10-06. So the commit is
forward compatibility only.

See also [[uhttpd-bump-checks]], [[iwinfo-bump-checks]].
