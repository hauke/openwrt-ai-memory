---
name: mpc85xx-simpleboot-wrapper-addresses
type: subsystem
description: simpleImage load/entry addresses must match the boot wrapper's simpleboot link address; AP3825i uses a preceding exception
learned: openwrt/openwrt#25541, 2026-10-27
---

PowerPC `arch/powerpc/boot/Makefile` invokes the wrapper with a `simpleboot-<board>` platform for both `simpleImage.<board>` and `simpleImage.initrd.<board>`. The wrapper defaults to `0x400000`; an OpenWrt image recipe's `KERNEL_LOADADDR` and `KERNEL_ENTRY` do not change that link address. A missing wrapper override can therefore leave a validly built image with conflicting addresses.

Verified by replaying the mpc85xx boot/platform patches with `patch -F0` against Linux v6.6.157 and executing the assembled wrapper's platform-selection case for each simpleImage board. The consolidated wildcard gives WS-AP3715i, TL-WDR4900, BR200-WP, HiveAP-330 and WS-AP3710i `0x1500000`. WS-AP3825i has an earlier case arm at `0x3000000`, matching its image recipe. Case ordering preserves that exception.
