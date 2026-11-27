---
name: uboot-envtools-no-pkg-release-bump
type: false-positive
description: adding a board arm to `package/boot/uboot-tools/uboot-envtools/files/<target>` customarily does NOT bump `package/boot/uboot-tools` PKG_RELEASE (4/174 commits since 2025-01, 0/56 for mediatek_filogic since 2025-06), so the bot's "Package Release Audit" warning there is noise
learned: openwrt/openwrt#25350, 2026-09-30
verified: for c in $(git log --format=%h upstream/main --since=2025-01-01 -- package/boot/uboot-tools/uboot-envtools/files/); do git show $c -- package/boot/uboot-tools/Makefile | grep -q '^+PKG_RELEASE' && echo $c; done | wc -l
---

The envtools board scripts are part of the `uboot-tools` package: there is no
Makefile under `uboot-envtools/`, so the bot attributes an edit there to
`package/boot/uboot-tools` and asks for a `PKG_RELEASE` bump in
`package/boot/uboot-tools/Makefile`.

Measured on `upstream/main` at 2026-09-30:

- 174 commits touched `uboot-envtools/files/` since 2025-01-01, and 4 bumped
  `PKG_RELEASE`: 6fb5b53af2 (LN6001), d9fcbfc585 (BPI-R2 fix), 3809dfe5c6
  (Sophos RED 15w) and 66fe390b73 (wndap360).
- 56 commits touched `files/mediatek_filogic` since 2025-06-01, and none bumped it.
  Neither JioRouter AX6000 device commit (fe3efbd7da, 552e617bd0) did.

A bump would not help anyone anyway. Every per-target script except `layerscape`
opens with `[ -e /etc/config/ubootenv ] && exit 0`, so it only runs against a
fresh config, and a board being added has no installs to upgrade. Don't repeat
the bot's warning on a device-add PR; at most, note it as a false positive with
these counts.

See also [[uboot-mediatek-bot-warnings-and-snand-clock]] (the same bot warning,
on `uboot-mediatek`) and [[pkg-release-not-bumped-on-release-branches]].

### 24.10 layout and precedent (verified 2026-10-27, #25444)

On `upstream/openwrt-24.10`, envtools is still a standalone package at
`package/boot/uboot-envtools/` (2024.07, release 1), rather than nested under
`uboot-tools`. All eight commits touching its `files/mediatek_filogic` since
2025-01-01 omit a release bump. Its script likewise exits when
`/etc/config/ubootenv` exists. Verified with `git log --format=%h
upstream/openwrt-24.10 --since=2025-01-01 --
package/boot/uboot-envtools/files/mediatek_filogic`, inspecting each commit's
Makefile diff and the script's opening guard.
