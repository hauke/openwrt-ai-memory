---
name: ppp-bump-checks
type: subsystem
description: ppp bumps — PKG_HASH via samba.org `.asc` (Paul Mackerras, fetch from keyserver.ubuntu.com), the `unshare -r` host harness that reaches pppd's auth checks, and 2.5.4's two new defaults (`strict-secrets-files` hard-fails group/world-accessible secrets; `strict-script-checks` fexecve()s scripts so `$0=/dev/fd/N`) plus the feed's `pptpd.init` that writes a 0644 chap-secrets; CORRECTED: `patch-id` does not settle "upstreamed" for ppp patches (use apply-both + `diff -r`); plus the 25.12 backport facts (first ppp version bump on any release branch, the filter-fix ordering conflict, plugin `pppd_version` check, OpenWrt-reachable GHSA set)
learned: openwrt/openwrt#25213 (ppp 2.5.3 -> 2.5.4), 2026-10-08; 25.12 backport + patch-id correction on openwrt/openwrt#25710, 2026-10-08
verified: grep -n 'strict_secrets_files\|S_IRWXG' pppd/utils.c (ppp-2.5.4); gh api "repos/openwrt/packages/contents/net/pptpd/files/pptpd.init?ref=openwrt-25.12" -q .content | base64 -d | grep -n 'CHAP_SECRETS\|umask\|chmod'; git log --oneline upstream/main..upstream/openwrt-24.10 -- package/network/services/ppp | grep -i update
---

**Hash.** `PKG_SOURCE_URL` is `download.samba.org/pub/ppp`, which ships
`ppp-X.tar.gz.asc` beside each tarball; the GitHub release `ppp-project/ppp` vX
carries the same file with a `digest`. The signer is Paul Mackerras, primary fpr
`DE8E 0156 1D82 76A4 DBFA EFCC 040F 1D49 EC9D BB8C`, signing subkey
`BF454B7D76B69BD78AB9A4699D9AEA772C63719F` (2.5.3 and 2.5.4 both). keys.openpgp.org
returns the key **without a user ID** ("skipped"), so fetch it from
`hkps://keyserver.ubuntu.com` instead.

**Dropped patch check.** Local patches written by the author upstream first carry a
`From <sha>` header with a pre-merge SHA. **CORRECTED (#25710): `git patch-id --stable`
does not settle it.** ppp's quilt patches have no `diff --git` lines, so patch-id prints
nothing. Once headers are added with awk, the 501 relax patch and upstream `6a4944fc7d2d`
still get *different* ids (f266c7fb… vs b1614301…), because diff split one `utils.c` hunk
differently. What works: apply the local patch and
`gh api repos/ppp-project/ppp/commits/<sha> -H 'Accept: application/vnd.github.diff'`
each to a copy of the old tarball, `diff -r` the two trees (identical for 501), then
`gh api repos/ppp-project/ppp/compare/<sha>...vX --jq .status` → `ahead`. The ppp patch dir has no
git-format headers at all (0/12 after 501 left), so the bot's header warnings on a
refresh are noise. Replaying the `include/quilt.mk` refresh loop works, but write the
series with `ls patches/*.patch | xargs -n1 basename` — `ls patches > patches/series`
lists `series` itself.

**Host runtime harness (~1 min).** `autoreconf -fi && ./configure` with the Makefile's
`CONFIGURE_ARGS`, minus `--with-atm`/`--with-static-pcap` (no host libatm or
`libpcap.a` needed), plus `--sysconfdir=$SCRATCHPAD/rt/etc`, then `make -C pppd`.
`unshare -r pppd nodetach notty debug logfd 2 require-chap name srv noipdefault
10.0.0.1:10.0.0.2 </dev/null` passes `ppp_privileged()` and runs `auth_check_options()`,
so anything about secrets files can be tested there. Files you own show up as owned by root.
`net-init`/`ip-up` only run after `/dev/ppp` opens, so the script path is unreachable;
test it with a 10-line C `open(O_PATH)` + `fexecve()` instead.

**2.5.4 behaviour (upstream, both on by default):**
- `strict-secrets-files` (`3e9e87018f53`): any `S_IRWXG|S_IRWXO` bit on a
  chap/pap/srp secrets file → `Can't use …: secret file has world and/or group access`,
  the secret is skipped and a server exits with "couldn't find any suitable secret".
  Up to 2.5.3 (+501) this was only a warning. `nostrict-secrets-files` (privileged)
  restores the warning. Runtime-verified for 0644 and 0640. In-tree `chap-secrets` is
  `INSTALL_CONF` (0600); RADIUS plugin files don't go through `ppp_check_access()`.
- `strict-script-checks` (Jaco Kroon, #627): `run_program()` opens the script `O_PATH`
  and calls `fexecve()`. musl 1.2.6 does `execveat(…, AT_EMPTY_PATH)`, so a `#!` script
  gets `$0=/dev/fd/N`. OpenWrt has `/dev/fd` from procd `files/hotplug.json`, and the
  netifd `ppp-up`/`ppp6-up`/`ppp-down` + `netifd-proto.sh` never read `$0`.
  `ppp_check_access()` accepts files owned by root **or** the euid.
- CAP_NET_ADMIN non-root support (`7df9dfe44036`, ppp#608) is a raw `capget` syscall, so
  there is no libcap dependency.

**Feed consumer to re-check at every ppp change.** openwrt/packages
`net/pptpd/files/pptpd.init` (master, 2026-10-08) appends logins to
`/var/etc/chap-secrets` with `>>`, no `chmod`/`umask`, and symlinks it to
`/etc/ppp/chap-secrets`. procd sets no global umask (only temporary `umask(0)` in
hotplug/coldplug/mkdev/early), so the file comes out 0644, which 2.5.4 rejects.
Not run on a device. xl2tpd's `xl2tp-secrets` is read by xl2tpd, not pppd.
`openwrt-25.12`'s `pptpd.init` is byte-identical to master's (rechecked 2026-10-08). The
kernel's `init_fs` umask is 0022 (`fs/fs_struct.c`), and neither `rc.common` nor
`functions.sh` changes it. A host run of the 2.5.4 harness as a CHAP server against a
0644 file prints the refusal plus "couldn't find any suitable secret". pptpd's
`pptpd-logwtmp.so` embeds `pppd_version[] = PPPD_VERSION`. pppd refuses a plugin whose
string differs from its own `VERSION` (2.5.4 `options.c:1880`). `pptpctrl.c:797` loads
that plugin only when `logwtmp` is set. So a feed package with a pppd plugin needs a
rebuild *and* a version change on any ppp bump, or apk keeps the stale `.so`.
- sstp-client's `sstp.sh` passes `replacedefaultroute`. Since 2.5.3 that only logs an
  option error and returns 1 (`ipcp.c:540`), and netifd's `ppp-up` adds the default
  route itself. rp-pppoe installs `pap-secrets` with `INSTALL_CONF`.

**Release-branch (25.12) facts, from the 2.5.3+2.5.4 backport.** No release branch
(21.02 through 24.10) ever took a ppp version bump after branching, so 25.12 has no
precedent for the behaviour changes. Cherry-picking `b25d90b7e4` (2.5.3) onto 25.12
conflicts in 310/500 hunk offsets and `PKG_RELEASE`, for this reason: 25.12 took the
precompiled-filter fix (4007488e13) on 2.5.2, *before* 2.5.3, while main took it
(f59200bc56) after. The correct resolution is +4 lines on both hunks. With both picks
applied, the ppp dir equals main's `b928103e17` exactly
(`git diff b928103e17 <head> -- package/network/services/ppp` is empty).
25.12's musl 1.2.5 `fexecve` is the same `execveat(AT_EMPTY_PATH)` code as main's, and
25.12's procd `hotplug.json` creates `/dev/fd`.

**Which ppp GHSAs reach OpenWrt** (the 9 published as of 2026-10-08). The normal case
is a netifd client running as root, not setuid. Read each advisory's *preconditions*
against the build, not just the affected component.
- **Reached by default:** GHSA-j686, the MS-CHAP OOB read. It is low severity, and the
  `config.h` from the Makefile's configure args has `PPP_WITH_CHAPMS 1`.
- **Config-gated:** CVE-2026-85495, the LCP overflow. It needs pppd to refuse PAP and EAP
  for its *own* authentication. netifd passes no `refuse-*` options and gives a password,
  so `ao->neg_upap` stays 1 (`auth.c:1453`, 2.5.3). Only a user who adds `refuse-pap
  refuse-eap` via `pppd_options` is exposed.
- **Not reached:**
  - PEAP x2 and EAP-TLS: `PPP_WITH_PEAP` and `PPP_WITH_EAPTLS` are undefined.
  - GHSA-3v58 and **both RADIUS advisories**: they need setuid-root plus an unprivileged
    user. They are *not* reached just because `ppp-mod-radius` ships, which is what this
    note said until #25710.
  - dhcpv6relay: not packaged.

See also [[libpcap-bump-checks]] (310 links `libpcap.a` statically),
[[package-version-bump-verification]], [[quilt-refresh-hunk-header-context]].

**MPPE option parsing (verified against cached ppp 2.5.3 during #24396, 2026-10-31).**
`pppd/ccp.c` registers `require-mppe`, `require-mppe-128`, `nomppe-40`
and `nomppe-stateful`; there is no `mppe-required` option, including in OpenWrt's
patches. `options.c` handles `o_bool` by assigning the value through `bool *`,
so the generic combined MPPE mask is normalized; the explicit 128-bit option
uses `OPT_A2OR` to OR the mask through `u_char *` instead. The shipped
`options.pptp` is loaded by `proto_pptp_setup()` (`files/ppp.sh`), not merely
documentation. Source verification: extract the cached `ppp-2.5.3.tar.gz`,
read `pppd/ccp.c:112-160` and `pppd/options.c:857-868`, and
`rg 'mppe-required|require-mppe|options.pptp' package/network/services/ppp`.
