---
name: odhcp6c-bump-checks
type: subsystem
description: odhcp6c bumps — 25.12 tracks odhcp6c `master` (not its `openwrt-25.12` branch) since 2cc8b562c1; hash reproduces from repos/odhcp6c with SUB=odhcp6c-<date>~<sha8>; 25.12 and main each keep their own PKG_RELEASE counter, so the bot's "not reset to 1" on a pick is noise; the package dir can be diffed against main to prove a full sync
learned: openwrt/openwrt#25614, 2026-10-06
verified: git log --format='%h %s' upstream/openwrt-25.12 -- package/network/ipv6/odhcp6c/Makefile; git diff <pr-head> upstream/main -- package/network/ipv6/odhcp6c/
---

`package/network/ipv6/odhcp6c` pins `$(PROJECT_GIT)/project/odhcp6c.git`. The sibling
checkout `harness/repos/odhcp6c` has `master`, `openwrt-24.10` and `openwrt-25.12`. Compare
with `gh api repos/openwrt/odhcp6c/commits` in case the local copy lags.

**Which upstream branch 25.12 follows.** Until `5c72cd46db` (2026-01-25), 25.12 took
"update to 25.12 Git HEAD" bumps from odhcp6c's `openwrt-25.12` branch, which stops at
`ee2949e` (2026-01-25). From `2cc8b562c1` (2026-06-04, a pick of main's `f15ed4610b`,
30+ security fixes) it tracks `master`. A 25.12 bump that names a `master` SHA is
therefore the established practice. Do not flag it.

**Hash.** The rawgit recipe in [[pkg-mirror-hash-reproducible]], run against the sibling
repo with `staging_dir/host/bin/tar` and `SUB=odhcp6c-<date with dots>~<sha8>`,
reproduced `f2673301…` (07d324ee, 2026-06-20) and `2194569b…` (10a52220, 2026-06-27).

**PKG_RELEASE.** Main and 25.12 each bump the counter in their own commits
(main `4b370c5097`, 25.12 `949e61ec65`). Main's PROJECT_GIT bumps never reset it. On
#25614 both branches were at `PKG_RELEASE:=3` by coincidence. The bot's
"version updated … but PKG_RELEASE was not reset to 1" is noise on a verbatim pick:
`PKG_VERSION` is `<date>~<sha8>` (`include/download.mk:13`), so ordering is correct
whatever the release number.

**Full-sync proof.** When a 25.12 pick brings the pin level with main, run
`git diff <head> upstream/main -- package/network/ipv6/odhcp6c/`. An empty result shows
that `files/` (dhcpv6.sh, dhcp scripts) is in sync too.

Build facts: `CMakeLists.txt` sets `C_STANDARD 11` and `-Werror`. Core-packages CI
(malta/be, x86/64) compiles it.

See also [[uhttpd-bump-checks]], [[rpcd-bump-checks]],
[[release-branch-toolchain-gates-backports]].
