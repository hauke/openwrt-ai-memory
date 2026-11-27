---
name: fw4-ruleset-runtime-ab-harness
type: tooling
description: firewall4's own test fixtures give 37 real rendered rulesets that load into a private netns under `unshare -rn` with a host-built nft, so an nftables/libnftnl change can be A/B-tested in ~3 min; carries the preprocessing the sandbox needs, the 8 fixtures that fail on every version and why, and which output differences are noise
learned: openwrt/openwrt#25253 (nftables 1.1.6 → 1.1.7), 2026-10-13
verified: grep -E '^nf_tables|^nf_conntrack_tftp' /proc/modules; unshare -rn true
---

**Source of the rulesets.** Every file in
`harness/repos/firewall4/tests/*/[0-9]*` contains `-- Expect stdout --` …
`-- End --` blocks. Each block is a complete fw4 ruleset
(`table inet fw4 / flush table inet fw4 / table inet fw4 {…}`). On main as of
2026-10 there are 37 of them. Extract them with a 10-line Python splitter.

**Host build.** The host has these, with headers:
- libmnl 1.0.5
- jansson 2.15
- bison 3.8.2
- flex
- autoreconf

The host kernel has `nf_tables` and most `nft_*` modules loaded. Build libnftnl
and nftables (OpenWrt's `CONFIGURE_ARGS` plus `--with-json`) into separate
prefixes, pointing `PKG_CONFIG_PATH` at the matching libnftnl prefix. Both pairs
build in parallel in about 2 min. For an old version, replay the base's
`patches/` with `patch -p1 -F0` first.

**Sandbox preprocessing** (apply to every ruleset, for both versions):
- Remove `ct helper … { … }` objects and `ct helper set` lines. Only
  `nf_conntrack_tftp` is loaded on the host, and a user namespace cannot autoload
  the others.
- Remove `flags offload;`.
- `ip link add <dev> type dummy` for every name in a flowtable `devices = {…}`.

**Running it.** One `unshare -rn` per ruleset and version, with
`LD_LIBRARY_PATH=<prefix>/lib`. Capture:
- `nft -c -f` and `nft -f`;
- `nft list ruleset`;
- the two queries fw4 parses: `nft --terse --json list sets inet` and
  `nft --terse --json list flowtables inet`;
- a round trip: `flush ruleset`, then `-f` of the listing.

**Baseline: 29/37 load.** The same 8 fail on 1.1.6 and on 1.1.7:
- "Could not resolve protocol name": `02_zones_08`, `03_rules_04`, `03_rules_15`.
  The sandbox has no usable `/etc/protocols` entry.
- "transport protocol mapping is only valid after transport protocol match":
  `03_rules_11_log`, a fixture with `dnat` to an address and port and no l4proto.
- `Operation not permitted` on `ip dscp set`: `03_rules_05_mangle`.
- "File not found" on an include: `06_includes_01`, `_04`, `_05`.

A difference in *which* fixtures load is the signal.

**Noise in output diffs:**
- Table `handle` numbers come from a host-global kernel counter and vary between
  runs.
- The JSON `metainfo` carries the version string.
- nftables ≥ 1.1.7 adds a `count` key to set JSON and sorts set elements
  differently in `list` output.
- 1.1.7 appends an "expected any of: …" list to syntax errors and a
  `(perhaps you must be root?)` line after any `EPERM`, even as root.

Normalise by dropping `metainfo` and comparing with `json.dumps(sort_keys=True)`.

See also [[sandbox-netns-veth-daemon-testing]], [[netfilter-libs-bump-checks]],
[[kernel-runtime-ab-test-x86-qemu]].
