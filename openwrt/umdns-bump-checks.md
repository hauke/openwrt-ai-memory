---
name: umdns-bump-checks
type: subsystem
description: umdns bumps — branch pins (23.05 tracks mdnsd's own openwrt-23.05 branch), seccomp safety via an nm -D import diff (umdns is the only core InstallSeccomp user), procd's TXT shape, why the IPv6 source check only sees fe80:: addresses, and that the 2026-10 umdns GHSAs live on openwrt/openwrt rather than openwrt/mdnsd, with Link: trailers as the precedent
learned: openwrt/openwrt#25620, 2026-10-06; 25.12 pick + 24.10 exposure on #25655, 2026-10-07
verified: grep -rl InstallSeccomp package/ | grep -v package-seccomp; gh api repos/openwrt/openwrt/security-advisories/GHSA-j2f2-273j-r86h (403) vs repos/openwrt/mdnsd/... (404) vs a made-up ID (404)
---

`package/network/services/umdns` pins `$(PROJECT_GIT)/project/mdnsd.git`. The sibling
checkout is `harness/repos/mdnsd`. `git ls-remote https://git.openwrt.org/project/mdnsd.git`
works from the sandbox and is the authoritative HEAD. Subdir is `umdns-<date>~<sha8>`.
The rawgit recipe in [[pkg-mirror-hash-reproducible]] reproduces the hash; paths are at most
90 characters, so there is no `@LongLink` trap. The cross-build recipe is in the mdnsd memory
(`mdnsd-build-recipe`).

**Branch pins (2026-10-07).**
- **main** is at `defe7cc` (#25620, merged as `11632ebe04cd` on 2026-10-05).
- **25.12** was at `dbee550`; #25655 picks `11632ebe04cd` verbatim. Bumps there are verbatim
  picks of main. 25.12's libubox/ubus/udebug pins (`7dd12784`/`24864e78`/`875e1a7a`) differ
  from main's, so check new library API use against 25.12's libubox pin. To compile against
  them, `git -C repos/libubox archive <pin> '*.h'` into `<dir>/libubox/` and put `-I<dir>`
  ahead of the staging include dir.
- **24.10** is at `1b5e7bf1`. Its bumps are separate commits (`924f06e76c`, #24297), because
  the Makefile context differs. As of 2026-10-07 it is exposed to both 2026-10 GHSAs: their
  `Fixes:` targets `0ce73d80dc0c` and `59e4fc98162d` are ancestors of `1b5e7bf1`. No 24.10
  PR was open.
- **23.05** tracks mdnsd's own `openwrt-23.05` branch at `7c675979` (2024-03-04). It took no
  2026 security bump.

Check whether a fix reaches a branch with `git -C repos/mdnsd merge-base --is-ancestor
<Fixes-sha> <pin>`. The `dns_query()` AVL bug (`0ce73d80dc0c`, 2025-05-28) is not on 23.05.
The TXT off-by-one (`59e4fc98162d`) is.

**Seccomp.** umdns is the only package under `package/` that calls `InstallSeccomp`
(`files/umdns.json`, enabled from `umdns.init`). A new syscall in a bump would arrive through a
new libc import. To check, cross-build both pins and diff
`$TC/bin/*-nm -D --undefined-only umdns | awk '{print $NF}' | sort`. For dbee550→defe7cc the
only difference was `strlcpy` disappearing (98 → 97 imports). This was reproduced with 25.12's
libubox headers on #25655.

**Inputs that bump-time behaviour changes meet.**
- **TXT entries.** `procd_add_mdns_service` (`procd.sh`) emits only `json_add_string` and
  already skips empty entries. A TXT type-check or empty-entry change in `service_load_blob()`
  therefore only affects hand-written `/etc/umdns/*.json`.
- **IPv6 sources.** `interface_add()` stores only addresses that start with `fe80` (the
  `ll_prefix` memcmp), with their kernel netmask (a /64). So `read_socket6()`'s
  `interface_valid_src()` effectively tests "same link-local /64", whatever the compare length.
  `cfg_no_subnet` disables the check.

**Advisories and the commit message.** mdnsd's own advisory (GHSA-jg8f, CVE-2026-55492) is on
`openwrt/mdnsd`. The two fixed by `33a031c`/`15a507e` (GHSA-j2f2-273j-r86h,
GHSA-fc92-h6gc-rjjx) are drafts on **`openwrt/openwrt`**. There they return 403. Under
`openwrt/mdnsd` they return 404, the same as a made-up ID. A 404 on the project repo therefore
does not mean "no advisory": probe both repos, and take the URL from the upstream commit's
`Link:` trailer. Security bumps carry `Link: …/security/advisories/<GHSA>` trailers even before
publication. `5b2c8f4ff9` linked GHSA-jg8f on 2026-06-16, and the advisory was published on
2026-07-19. uhttpd `ecbb5f6e9f` does the same.

See also [[uhttpd-bump-checks]], [[rpcd-bump-checks]], [[iwinfo-bump-checks]].
