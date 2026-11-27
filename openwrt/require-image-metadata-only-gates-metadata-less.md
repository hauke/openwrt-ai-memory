---
name: require-image-metadata-only-gates-metadata-less
type: false-positive
description: Setting REQUIRE_IMAGE_METADATA=1 in a target's platform.sh only adds rejection of images *without* fwtool metadata; images that carry metadata get the supported_devices/compat_version check either way, so a mismatched DT compatible was already failing before the flag
learned: openwrt/openwrt#25443, 2026-10-04
verified: sed -n '27,40p' package/base-files/files/lib/upgrade/fwtool.sh
---

In `package/base-files/files/lib/upgrade/fwtool.sh`, `fwtool_check_image()` reads
`REQUIRE_IMAGE_METADATA` only in the "Image metadata not present" branch (lines
31-38). Whenever metadata is present, the `board_name` vs `supported_devices` match and
the `compat_version` major check run whether the flag is set or not.

So for a PR that enables the flag, the only question is whether every sysupgrade
recipe of the target ends in `append-metadata`. Check `Device/Default` and the shared
`Device/*` fragments in `image/Makefile` as well as the per-device overrides. Whether
some board's compatible matches its `SUPPORTED_DEVICES` is a separate, pre-existing
question that the flag neither causes nor fixes. A forced flash (`-F`) bypasses the
new rejection as before. See also [[bcm47xx-board-name-from-kernel-board-table]].
