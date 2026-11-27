---
name: mtd-trx-host-harness-and-ci-gap
type: tooling
description: mtd's per-target objects (trx.o, imagetag.o, seama.o, …) are never compiled by the core-packages CI (malta/be + x86/64 only); trx.c runs on the host under ASan with a wrapped ioctl + stubbed mtd_open; mtd src fixes customarily don't bump PKG_RELEASE
learned: openwrt/openwrt#25284, 2026-09-26
verified: grep '^obj\.' package/system/mtd/src/Makefile; git log --format=%h -12 upstream/main -- package/system/mtd/src
---

`package/system/mtd/src/Makefile` links extra objects per `$(TARGET)`:
`obj.brcm = trx.o` for bcm47xx/bcm53xx/mediatek/ramips (all little-endian, so
the raw `trx->len` reads are consistent), `imagetag.o` for bcm63xx/bmips, and
seama/wrg/wrgg/tpl for others. The "Build all core packages" CI job builds only
malta/be and x86/64, where none of these is linked. A green check therefore says
nothing about these files; compile them yourself.

Host recipe (took about 2 minutes). Copy `trx.c crc32.c crc32.h mtd.h` to `$SCRATCHPAD`. Write a `h.c` that defines
`quiet, mtdsize, erasesize, opt_trxmagic`, stubs `mtd_open` (open a regular
file), `mtd_check_open`, `mtd_block_is_bad`, `mtd_erase_block`, and provides
`__wrap_ioctl` filling `mtd_info_user.size`. Then build it:
`gcc -fsanitize=address -Wl,--wrap=ioctl h.c trx.c crc32.c`. Count
`/proc/self/fd` entries around the call to detect fd leaks, and use
`setvbuf(stdout,0,_IONBF,0)` or ASan's abort eats the output. `/usr/include/mtd/mtd-user.h`
is present on the host; `-m32` is not (no multilib).

Behaviour worth knowing: `crc32()` in `crc32.h` takes `int len` and loops
`while (--len >= 0)`, so a wrapped/huge `size_t` length that truncates negative
reads nothing. Only lengths in roughly `(size, 0x8000000b]` overread.

PKG_RELEASE: `package/system/mtd` has a real `PKG_RELEASE:=28` (not
COMMITCOUNT), so the bot's bump warning is technically applicable. Still, 11 of the
12 most recent `src/` fixes on main did not bump it. That is precedent, not a
blocker.
