---
name: map-mapcalc-eval-surface
type: subsystem
description: map.sh `eval`s mapcalc's stdout. Only `RULE_n_BR`, `RULE_n_DMR` and `RULE_n_PD6IFACE` ever carried raw input; everything else is int or inet_ntop output. DHCPv6-provisioned BR/DMR are inet_ntop-formatted by odhcp6c, so only the UCI `rule`/`peeraddr`/`tunlink` options can carry shell metacharacters. The later `$(eval "echo \$RULE_…")` reads do not re-parse, and nothing outside the package reads `/tmp/map-*.rules`.
learned: openwrt/openwrt#26427 (GHSA-2hqr-2767-6cv9 fix), 2026-11-04
verified: grep -n 'printf("RULE_' package/network/ipv6/map/src/mapcalc.c; grep -n 'br=%s\|dmr=%s' harness/repos/odhcp6c/src/script.c
---

`package/network/ipv6/map/files/map.sh` runs
`RULE_DATA=$(mapcalc ${tunlink:-\*} $rule)` and then `eval`s the output.
Unquoted until #26427, it is `eval "$RULE_DATA"` from then on.

**What mapcalc prints.** FMR, EALEN, PSIDLEN, OFFSET, PREFIX4LEN/6LEN and PD6LEN
are `%d`. IPV4PREFIX, IPV6PREFIX, IPV6PD, IPV6ADDR and IPV4ADDR come from
`inet_ntop()`. PORTSETS is `'n-m …'`, integers only.
- BR and DMR are copied from the rule string after `getsubopt()`, and are not
  validated.
- PD6IFACE is `argv[1]` (tunlink, or `*`) or the netifd interface name from the
  ubus dump.
- `Skipped invalid …` messages echo raw input but go to stderr, which the
  `$(…)` does not capture.

All three raw values were blamed to `bb932910dd0c` (2014, "Initial support for
MAP-E and Lightweight 4over6 protocol"). That commit is the `Fixes:` target for
anything in this area. Since #26427 they are printed through
`print_shell_value()`, which single-quotes and escapes `'` as `'\''`.

**Where input comes from**
- DHCPv6: odhcp6c `s46_to_env()` in `src/script.c` (pin `10a52220`) builds
  `br=`/`dmr=` from `inet_ntop()`. A rogue DHCPv6 server cannot inject shell
  syntax through them.
- UCI: `rule` is free-form. `peeraddr` is spliced into a `rule` that map.sh
  builds, so a comma in it can add `pd=`/`pdlen=` options. `tunlink` becomes
  argv[1].
- `$rule` and `${tunlink}` are passed unquoted. A value reaching mapcalc
  through map.sh therefore never contains IFS whitespace: it is split into
  separate rules first. This is why a DMR cannot inject extra tokens into the
  `echo config … > /proc/net/nat46/control` string.

**Downstream.** Reads like `$(eval "echo \$RULE_${k}_BR")` expand the variable
once and do not re-parse it, so a quoted value stays inert. They are unquoted,
though, and still glob.
- With an explicit `pdlen=` and no `tunlink`, PD6IFACE is `*`.
  `json_add_string link $(…)` then receives the first filename in netifd's cwd
  (`/lib/netifd/proto`). This predates #26427 and was harmless only by accident.
- netifd's `system_add_ip6_tunnel()` rejects a `remote` that is not an IPv6
  literal (`inet_pton(AF_INET6)`). A BR therefore has to be an address for
  MAP-E/lw4o6 to work at all.

**Consumers.** A 2026-11-04 GitHub code search of the openwrt org found
`/tmp/map-<cfg>.rules`, `RULE_BMR`, `PD6IFACE` and `mapcalc` only in
`package/network/ipv6/map/`, plus the archive/chaos_calmer copies. Nothing in
LuCI or packages reads them, so changing the output format breaks nobody.

**Branches.** On 2026-11-04 map.sh and mapcalc.c were identical on main, 25.12,
24.10 and 23.05, all at `PKG_RELEASE:=7`. Only `src/CMakeLists.txt` differs, on
24.10/23.05, from the cmake-4 edit `9bd2c55a33`.

Runtime method: [[netifd-proto-handler-ash-host-harness]]. GHSA `Link:` and
draft-state checks: [[uhttpd-bump-checks]].
