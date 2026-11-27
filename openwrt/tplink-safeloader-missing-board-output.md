---
name: tplink-safeloader-missing-board-output
type: tooling
description: An unknown SafeLoader board ID can leave both images absent while the image recipe returns success
learned: openwrt/openwrt#26171, 2026-11-22
verified: git show b2a4921f1b:include/image-commands.mk
---

The ramips `Device/tplink-safeloader` template runs the host SafeLoader
for both factory and sysupgrade. The command in `Build/tplink-safeloader`
moves the new image into place on success and removes the existing
intermediate output on failure. The removal can succeed even when the
tool exited 1. A passing build therefore needs an artifact check when
adding a SafeLoader board ID.

A host-only check took under a second here. Resolve `PKG_SOURCE_VERSION`
from `tools/firmware-utils/Makefile`, extract that revision with
`git archive` from the mounted firmware-utils repository, and build
`tplink-safeloader` with CMake. Invoke it with `-B <board> -V <rev>
-k <kernel> -r <rootfs> -o <output> -j` and repeat with `-S` for
sysupgrade. Two 4096-byte zero-filled input files suffice to check
whether the packer recognizes the ID and produces both files.
`tplink-safeloader -i <factory image>` prints the generated partition
table and support list.
