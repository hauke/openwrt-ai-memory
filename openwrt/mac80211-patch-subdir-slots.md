---
name: mac80211-patch-subdir-slots
type: subsystem
description: mac80211 patch subdirs only apply if package/kernel/mac80211/Makefile has a PatchDir *and* a Quilt/RefreshDir line for them; `rtl/` already has both on main though no such dir exists, and 721 lines is the largest patch in the tree
learned: openwrt/openwrt#24677, 2026-08-29
verified: grep -n 'PATCH_DIR)/rtl,rtl/' package/kernel/mac80211/Makefile  # 356 and 373
---

`package/kernel/mac80211/patches/<subdir>/` is not scanned automatically. Each
subdir needs a **pair** of lines in `package/kernel/mac80211/Makefile`:
`$(call PatchDir,$(PKG_BUILD_DIR),$(PATCH_DIR)/<d>,<d>/)` inside `Build/Patch`,
and `$(call Quilt/RefreshDir,...)` inside `Quilt/Refresh/Package`. Missing the
first means the patches never apply; missing the second means
`make package/mac80211/refresh` silently skips them, which is how a
hand-edited hunk header survives a claimed refresh.

`rtl/` carries both lines on `main` (356 and 373) even though no `patches/rtl`
directory exists there, so a PR that adds the first `rtl` patch correctly
touches no infrastructure — do not flag it as missing.

Size baseline for judging "add a driver as a backports patch" PRs: the largest
existing patch in that tree is 721 lines
(`brcm/870-04-rpi-6.12-brcmfmac-non-upstream-support-DS1-exit-firmware-re-download.patch`),
and all 164 patches together come to 15 326 lines.

Coexistence of a new `rtl8192X-common` module with the existing single-module
driver it was copied from is not a module-load conflict: upstream `rtl8192se`
contains **zero** `EXPORT_SYMBOL*`, so a new module exporting the same
`rtl92s_*` names collides with nothing. Check with
`grep -rho 'EXPORT_SYMBOL[_A-Z]*(\([a-z0-9_]*\))'` over both trees before
raising it.

The real correctness cost of such a copy is drift: `config RTL8192S_COMMON` is
selected only by the new driver, so `rtl8192se` keeps its own copies and later
fixes to it never reach the copy.

See also [[kernel-patch-apply-check-without-buildroot]].
