---
name: device-name-vs-board-name
type: subsystem
description: In include/image.mk the device's `$(1)` names the image *files*, `DEVICE_NAME` is the `profiles.json` id (what ASU passes as `PROFILE=`), and `BOARD_NAME` only feeds `sysupgrade-tar --board` (the `sysupgrade-<x>/` dir); overriding `DEVICE_NAME` collides ids or breaks ASU, and ASU profile renames are routinely backported
learned: openwrt/openwrt#25443, 2026-10-04
verified: grep -n 'DEVICE_NAME := $(1)\|DEVICE_IMG_NAME = \|DEVICE_ID="$(DEVICE_NAME)"' include/image.mk; grep -n 'BOARD_NAME' include/image-commands.mk
---

Three names, three jobs (25.12 line numbers):

- `$(1)`, the `define Device/<x>` name, goes into `DEVICE_IMG_NAME = $$(DEVICE_IMG_PREFIX)-$$(1)-$$(2)`
  (`include/image.mk:488`), so it decides **image filenames**. Renaming the define renames
  the published files.
- `DEVICE_NAME` defaults to `$(1)` (`:469`) and is passed as `DEVICE_ID` to
  `json_add_image_info.py` (`:788`, `:845`), so it is the **`profiles.json` key**.
  `json_overview_image_info.py` merges entries sharing a key, so two recipes with the
  same `DEVICE_NAME` become one profile. That one profile has the last one's
  `supported_devices` and both image lists: 25.12.0 imx/cortexa9 `ventana`.
  An id that differs from `$(1)` also breaks ASU, which builds `PROFILE=<id>`
  (25.12 `ten64-mtd` vs ImageBuilder `traverse_ten64_mtd`).
- `BOARD_NAME` (initialised in `Device/Default`, in `DEVICE_VARS`) is read only by
  `sysupgrade-tar --board` (`include/image-commands.mk:741`) and the GL/Teltonika
  `"board"` metadata. It names the `sysupgrade-<x>/` directory that
  `nand_do_platform_check "<x>"` looks for (`nand.sh:496`). That makes it the right
  place to keep a legacy name, and moving a `DEVICE_NAME := foo` override to
  `BOARD_NAME := foo` leaves the sysupgrade tar layout byte-identical.

Checking the effect of such a change needs no build: compare
`curl -s https://downloads.openwrt.org/releases/<ver>/targets/<t>/<st>/profiles.json`
against `…/snapshots/…` once `main` has it. Also note that `DEFAULT := n` profiles are
absent from published `profiles.json`, so renaming them changes nothing users see.

Renaming profiles for ASU on a release branch has precedent and is not itself a
deviation: `6d7fbcccac` (sunxi, 25.12), `c77f9c834d` (bcm53xx, 24.10, merged by Hauke),
`42ad77a4a6` (bcm53xx mx64, 25.12). See also [[device-alt-is-titles-only]] and
[[bcm47xx-board-name-from-kernel-board-table]].
