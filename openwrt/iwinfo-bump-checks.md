---
name: iwinfo-bump-checks
type: subsystem
description: libiwinfo bumps — PKG_NAME is `libiwinfo` (subdir `libiwinfo-YYYY.MM.DD~<sha8>`), hash reproduces from repos/iwinfo; `IWINFO_ABI_VERSION` (20230701) is hand-kept and did NOT follow the 5f4c213 scanlist-struct growth, so diff `include/iwinfo.h` instead of trusting it; rpcd walks scan results by sizeof(struct) and indexes width tables with entry fields
learned: openwrt/openwrt#25591, 2026-10-04
verified: git -C harness/repos/iwinfo diff <old-pin>..<new-pin> --stat -- include/iwinfo.h; git log -G 'IWINFO_ABI_VERSION:=' upstream/main -- package/network/utils/iwinfo/Makefile
---

`package/network/utils/iwinfo` pins `$(PROJECT_GIT)/project/iwinfo.git`, which is
the sibling checkout `harness/repos/iwinfo`. The GitHub mirror `openwrt/iwinfo`
(`gh api repos/openwrt/iwinfo/commits`) tells you whether the local checkout lags.

**Hash.** `PKG_NAME:=libiwinfo`, so `SUB="libiwinfo-<date with dots>~<sha8>"`, not
`iwinfo-…`. The rawgit recipe in [[pkg-mirror-hash-reproducible]], run against the
sibling repo with `staging_dir/host/bin/tar`, reproduced `a9ed29ea…` (f5dd57a8,
2026-01-14) and `e58dab2e…` (66bdd1a0, 2026-05-26). `/home/hauke/openwrt/dl` keeps
every `libiwinfo-*.tar.zst`, but those files are no evidence for a new pin's hash,
because the download step only keeps a tarball that already matches the declared
hash.

**ABI.** `IWINFO_ABI_VERSION:=20230701` in the package Makefile is maintained by
hand. It last changed in `a226153067` (2023-07-01). Two later iwinfo commits
changed `include/iwinfo.h` without a bump:

- `268a662` (802.11be);
- `5f4c213`, which appended `he_chan_info`/`eht_chan_info` to
  `struct iwinfo_scanlist_entry`. It reached OpenWrt via `c996ae7602` and has been
  in `v25.12.0-rc1` and later.

rpcd's `iwinfo.c` walks the scan buffer in steps of
`sizeof(struct iwinfo_scanlist_entry)`, so growing that struct is a real ABI
change. When reviewing a bump, run `git diff <old>..<new> -- include/iwinfo.h`;
an empty diff means no ABI change. Do not take an unchanged version number as
proof of either.

**Scan path.** `nl80211_get_scanlist()` tries
`nl80211_get_scanlist_wpactl()` (the wpa_supplicant control socket) first for
every non-`radioX` interface. Before `6e198d3` (2026-05-26), that path did not
clear the HT/VHT/HE/EHT fields of each entry. rpcd (`iwinfo.c` ~424-454 at
25.12's pin `e37ed9d8`) uses `secondary_chan_off`/`chan_width` from those fields
as indexes into `ht_secondary_offset[]`, `ht_chan_width[]`, `vht_chan_width[]` and
`eht_chan_width[]`. Uncleared stale values can therefore make rpcd read out of
bounds and crash. That makes `6e198d3` a crash fix, not cosmetic.

**25.12.** iwinfo backports to `openwrt-25.12` are verbatim picks of `main`
(`073a8d07e9`, `787c268cbc`, `5f724fc319`). Both branches pinned `f5dd57a8`
before 2026-05-26. Compare the package dir with
`git diff <head> upstream/main -- package/network/utils/iwinfo/`.

See also [[uhttpd-bump-checks]], [[backport-trailer-names-merged-main-sha]].
