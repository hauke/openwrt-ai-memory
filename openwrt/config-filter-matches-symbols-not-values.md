---
name: config-filter-matches-symbols-not-values
type: false-positive
description: config-filter entries written as unset booleans also remove matching string symbols because kconfig.pl config_sub matches symbol names only
learned: openwrt/openwrt#25925, 2026-10-31
verified: perl scripts/kconfig.pl - /tmp/harness/kcfg-new/.config target/linux/generic/config-filter
---

`include/target.mk` applies `generic/config-filter` through `scripts/kconfig.pl` subtraction. `config_sub()` matches the filter keys against symbol names and ignores their values. Consequently `# CONFIG_CC_(CAN|HAS|HAVE|IS|OPT|VERSION)_.* is not set` removes the string `CONFIG_CC_OPT_INLINE_MEMSET="-finline-stringops=memset"` too. A separate `CONFIG_CC_OPT_INLINE_MEMSET=.*` entry is unnecessary. Verified with a real v6.18.60 armsr/armv8 oldconfig output and the subtraction command above: the string is present before filtering and absent afterwards.
