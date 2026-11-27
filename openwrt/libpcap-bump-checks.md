---
name: libpcap-bump-checks
type: subsystem
description: libpcap is not on GitHub releases — PKG_HASH is settled by tcpdump.org's detached GPG signature; pppd statically links libpcap.a (ppp patch 310) and calls `bpf_filter()`, deprecated from 1.10.7
learned: openwrt/openwrt#25384 (libpcap 1.10.6 -> 1.10.7), 2026-09-26
verified: gpg --verify libpcap-1.10.7.tar.xz.sig (key https://www.tcpdump.org/release/signing-key.asc, fpr 1F16 6A57 42AB B9E0 249A 8D30 E089 DEF1 D9C1 5D0D); grep -n 'libpcap.a\|PPP_WITH_FILTER' package/network/services/ppp/patches/310-precompile_filter.patch
---

**Hash check.** The GitHub-digest trick in [[package-version-bump-verification]] does not
apply: `PKG_SOURCE_URL` is `https://www.tcpdump.org/release/`, which ships `.tar.gz` and
`.tar.xz` with a `.sig` next to each. Verify with a throwaway keyring:

```sh
export GNUPGHOME=$SCRATCHPAD/gpg; mkdir -p -m700 $GNUPGHOME
curl -sSLO https://www.tcpdump.org/release/signing-key.asc && gpg -q --import signing-key.asc
curl -sSLO .../libpcap-X.tar.xz{,.sig}; gpg --verify libpcap-X.tar.xz.sig libpcap-X.tar.xz
```

The same key signs tcpdump releases (`package/network/utils/tcpdump`).

**The build checks are quick.** Upstream `CHANGES` inside the tarball carries the CVE list
for comparison. A host `cmake` + `make` of the patched tree with the Makefile's exact
`CMAKE_OPTIONS` takes under a minute, and `SOVERSION` is `${PACKAGE_VERSION_MAJOR}`, so
`ABI_VERSION:=1` holds across 1.x. `DISABLE_DPDK` is a hard `set(... ON)`, not an
`option()`, so its absence from the `option(` grep is not a removed option. From 1.10.7
on, a CMake `WARNING` about experimental remote capture is expected with
`ENABLE_REMOTE=ON` (the `rpcapd` package).

**Consumers.** The libpcap users in `package/` are tcpdump, ppp, thc-ipv6, xdp-tools, ead
and kselftests-bpf. Of those checked (tcpdump 4.99.6, ppp 2.5.3, thc-ipv6 3.8, ead's local src; xdp-tools and kselftests-bpf not checked) only **pppd** calls `bpf_filter()` (`pppd/demand.c`, dial-on-demand).
OpenWrt's `310-precompile_filter.patch` defines `PPP_WITH_FILTER` and links
`$(STAGING_DIR)/usr/lib/libpcap.a` **statically**, so:
- BPF-interpreter CVE fixes reach pppd only when ppp is rebuilt (`PKG_BUILD_DEPENDS:=libpcap`);
- the 1.10.7 `PCAP_DEPRECATED` on `bpf_filter()` gives a warning only, because ppp builds
  without `-Werror`. It would break the build if `bpf_filter()` were ever removed.

ead (static `libpcap.a` too) passes `htons(ETH_P_IP)` to `pcap_set_protocol_linux()`, which
takes host byte order, so on little-endian it binds proto 0x0008 and captures nothing —
see [[ead-host-test-and-daemon-defects]].
