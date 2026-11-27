---
name: netfilter-libs-bump-checks
type: subsystem
description: libnftnl/nftables/libnetfilter_conntrack bumps — PKG_HASH via netfilter.org `.sig` (Netfilter Core Team key …6ACF2B21 from keyserver.ubuntu.com; netfilter.org's coreteam-gpg-key.txt is an expired 2001 DSA key), soname = current−age of `Make_global.am` LIBVERSION, `libnftnl.map` ends `local: *` so a header-only function "dropped" upstream is no ABI break, ~1 s host build to `nm -D` diff exports; in-tree consumers are nftables and iptables-nft only; nftables half: `libnftables.so` imports versioned `LIBNFTNL_NN` symbols (libnftnl commit must come first, `+libnftnl` stays unversioned), and nftables' `PKG_FIXUP:=autoreconf` existed only for the 1.1.6 nftversion.h patches; libnetfilter_conntrack half: pre-2025 tarballs are signed by the older, expired Core Team key …8A1420E4, its consumers are dnsmasq + iptables, and OpenWrt never enables `CONFIG_NF_CONNTRACK_TIMESTAMP`
learned: openwrt/openwrt#25252 (libnftnl 1.3.1 -> 1.3.2), 2026-10-13; nftables section openwrt/openwrt#25253 (nftables 1.1.7), 2026-10-13; libnetfilter_conntrack section openwrt/openwrt#25251 (1.1.0 -> 1.1.1), 2026-10-13
verified: gpg --verify libnftnl-1.3.2.tar.xz.sig (fpr 8C5F7146A1757A65E2422A94D70D1A666ACF2B21, also signs libnftnl-1.3.1, nftables-1.1.7 and libnetfilter_conntrack-1.1.1); grep LIBVERSION Make_global.am; grep -rln libnftnl package/ --include=Makefile; grep -rn CONNTRACK_TIMESTAMP target/linux/generic/config-6.18 package/kernel/linux/modules/
---

**Hash.** `PKG_SOURCE_URL` is `https://netfilter.org/projects/<pkg>/files`, which serves
`.tar.xz`, `.tar.xz.sig` and `.tar.xz.sha256sum` side by side. The `.sha256sum` is on
the same server, so it only cross-checks. The signature is the real check:

```sh
export GNUPGHOME=$SCRATCHPAD/gnupg; mkdir -p -m700 $GNUPGHOME
gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys 8C5F7146A1757A65E2422A94D70D1A666ACF2B21
gpg --verify libnftnl-X.tar.xz.sig libnftnl-X.tar.xz
```

Do not use `https://www.netfilter.org/files/coreteam-gpg-key.txt`: it is an old DSA key
that expired in 2006 and signs nothing current. For continuity, verify the old tarball
from `/home/hauke/openwrt/dl` against its own `.sig` too. It was the same key for
libnftnl 1.3.1 and 1.3.2 and for nftables 1.1.7. The dl cache has no new tarball until
someone builds it.

**`ABI_VERSION`.** libnftnl uses libtool `-version-info $(LIBVERSION)` from
`Make_global.am`, so the soname major is current − age. 1.3.1 had `18:0:7` and 1.3.2 has
`19:0:8`: both give `.so.11`, which matches `ABI_VERSION:=11`.

**"Drop foo()" in the changelog is not necessarily an ABI break.** `src/libnftnl.map`
ends with `local: *`. A function is exported only if it has `EXPORT_SYMBOL(fn)` *and*
appears in the map. `nftnl_set_clone()` / `nftnl_set_elem_clone()` were declared in
`set.h` but never exported, so their removal in 1.3.2 changed nothing. Settle it with a
host build of both trees. The sandbox host has libmnl 1.0.5 with headers, a plain
`./configure && make` takes about 1 s, and then:

```sh
nm -D --defined-only src/.libs/libnftnl.so | awk '{print $3}' | sort   # diff old vs new
```

**Consumers.** Only `package/network/utils/nftables` and
`package/network/utils/iptables` (the `iptables-nft` binaries) depend on libnftnl. No
sibling repo in `harness/repos/` uses it: firewall4 runs the `nft` CLI. Each nftables
release raises its floor in `configure.ac` (`PKG_CHECK_MODULES([LIBNFTNL],
[libnftnl >= …])`): 1.1.6 needs ≥ 1.3.1 and 1.1.7 needs ≥ 1.3.2. That is why nftables
bump PRs usually carry the libnftnl bump as their first commit. iptables 1.8.10 needs
≥ 1.2.6.

Most of libnftnl's own changes are to the `*_snprintf` debug output (the 1.3.2
data_reg/byteorder series). Diff `src/expr.c` and `src/expr/data_reg.c` before claiming
a runtime change to rule building.

General recipe: [[package-version-bump-verification]]. Same signature-based check for
another non-GitHub upstream: [[libpcap-bump-checks]].

**nftables side** (learned on #25253, 1.1.6 → 1.1.7):

- **Runtime coupling is stricter than the configure floor.** `libnftables.so` imports
  versioned symbols: 1.1.6 needs `LIBNFTNL_18`, 1.1.7 needs `LIBNFTNL_19`.
  `objdump -T libnftables.so.1 | grep LIBNFTNL_` shows them. Run against the older
  libnftnl, nft dies with ``version `LIBNFTNL_19' not found``. So:
  - the libnftnl commit must precede the nftables one;
  - `DEPENDS:=+libnftnl` is unversioned, and #21096 (1.1.6) landed that way too.
- **`libnftables` ABI:** `libnftables_LIBVERSION` in `Makefile.am` (`2:0:1` →
  `.so.1`, unchanged through 1.1.7) plus `src/libnftables.map`.
- **`PKG_FIXUP:=autoreconf` history:**
  - 92d10e2cdf removed it.
  - 86184b18d2 re-added it *only* because its reproducibility patches created
    `nftversion.h.in`.
  - From 1.1.7 the tarball ships that file, and its Autoconf 2.72 `configure`
    already has `BUILD_STAMP=${SOURCE_DATE_EPOCH:-$(date +%s)}`.
  - A host build without autoreconf gave a byte-identical stripped
    `libnftables.so.1.1.0`, with no aclocal/automake/bison rerun.
  - If a later bump still carries the line, it is removable.
  - `SOURCE_DATE_EPOCH` reaches configure via `include/toplevel.mk`'s
    `export`.
- **Bison:** the tarball's `src/parser_bison.c` is newer than `parser_bison.y`, so it
  is never regenerated. Even if it were, `tools/bison` is 3.8.2, which is ≥ the 3.6
  the 1.1.7 extended-error path wants.
- **firewall4 consumes JSON, not just the CLI exit code.** It parses
  `nft --terse --json list sets inet` and `list flowtables inet`
  (`fw4.uc` `nft_json_command`) and reads only `table`/`name`/`type`. Runtime A/B
  over fw4's own fixtures: [[fw4-ruleset-runtime-ab-harness]].

**libnetfilter_conntrack** (learned on #25251, 1.1.0 → 1.1.1):

- **Two signing keys.** 1.1.1 (2026-02) is signed by the same `…6ACF2B21` key. The 1.1.0
  tarball (2024) is signed by an older Core Team key, `37D964ACC04981C75500FB9BD55D978A8A1420E4`.
  That key is on keyserver.ubuntu.com, verifies as "Good signature" and is marked
  `[expired]`. Fetch both keys when you verify the old tarball for continuity.
- **Soname.** `LIBVERSION` in `Make_global.am` was `11:0:8` in both releases. That gives
  `.so.3` (`.so.3.8.0`), which matches `ABI_VERSION:=3`.
- **Host build.** The sandbox host has libmnl 1.0.5 and libnfnetlink 1.0.2 with
  headers. `./configure -q && make` builds either tree in seconds. Then run the same
  `nm -D --defined-only` diff as above; 1.1.0 and 1.1.1 both export 162 symbols,
  identically.
- **Consumers.** In-tree, `grep -rl libnetfilter.conntrack package/` finds only
  `dnsmasq` and `iptables`. `conntrack-tools` and other consumers live in the
  packages feed.
- **New attributes reach nobody on stock images.** 1.1.1's only functional change
  parses `CTA_TIMESTAMP_EVENT`. The kernel side is 601731fc7c61 (v6.14), and the kernel
  emits it only with `CONFIG_NF_CONNTRACK_TIMESTAMP`. That option is
  `is not set` in `target/linux/generic/config-6.18`, and no `kmod-*` KCONFIG or
  target config enables it. Before calling a conntrack feature user-visible, check
  which `CONFIG_NF_CONNTRACK_*` it hangs off. `kmod-nf-conntrack-netlink` forces
  only `CONFIG_NF_CONNTRACK_EVENTS=y`.
- **Adding an attribute is append-only by convention.** Upstream inserts the new
  `ATTR_*` before `ATTR_MAX` and the new `CTA_*` before `__CTA_MAX`. `struct
  nf_conntrack` is opaque, so its growth is not ABI. `__NFCT_BITSET` (3 × 32 bits)
  caps `ATTR_MAX` at 96, and 1.1.1 is at 76. A bump that pushes `ATTR_MAX` past 96
  needs a closer look.
