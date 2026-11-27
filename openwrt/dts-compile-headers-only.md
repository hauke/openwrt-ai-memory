---
name: dts-compile-headers-only
type: tooling
description: Most OpenWrt board DTS trees bottom out in the target's own dts dir, so they compile with nothing but `include/dt-bindings` from linux.git — ~10 s, no kernel tarball, no patch series
learned: openwrt/openwrt#24771, 2026-08-19
verified: compiled target/linux/lantiq/dts/vr9_avm_fritz5490.dts at both upstream/main and the PR head and diffed the decompiled trees
---

Before unpacking a kernel tarball and applying a patch series to compile a DTS,
check whether the include chain actually needs one. Grep the top of the SoC
`.dtsi`: if it starts with `/dts-v1/;` and only `#include <dt-bindings/...>`
(true for `target/linux/lantiq/dts/vr9.dtsi`, and for most non-ARM OpenWrt
targets that carry their own SoC dtsi), the tree is self-contained and the
kernel headers are all that is missing.

```sh
G=<linux.git>
git --git-dir=$G archive v6.12.103 include/dt-bindings | tar x -C $SCRATCHPAD/hdr
# dt-bindings/input/input.h includes "linux-event-codes.h", which is a symlink
# to ../../uapi/linux/input-event-codes.h — extract it too or cpp dies:
git --git-dir=$G archive v6.12.103 include/uapi/linux/input-event-codes.h | tar x -C $SCRATCHPAD/hdr

cpp -nostdinc -I $SCRATCHPAD/hdr/include -I target/linux/<plat>/dts \
    -undef -x assembler-with-cpp target/linux/<plat>/dts/<board>.dts -o out.pre
dtc -I dts -O dtb -o out.dtb out.pre
dtc -I dtb -O dts out.dtb -o out.dts      # effective tree
```

Use the tag matching the target's `KERNEL_PATCHVER` (`grep KERNEL_PATCHVER
target/linux/<plat>/Makefile`).

**The useful move is doing it twice** — once at `upstream/main`, once at the PR
head, via `git archive <rev> target/linux/<plat>/dts | tar x -C <tmp>` — and
diffing the two decompiled trees. That settles overrides, `/delete-property/`,
alias removals and "did this change anything else?" in one command, and it also
shows whether the PR adds any new `dtc` warning (the pre-existing lantiq/vr9
`pci_bridge` and `simple_bus_reg` warnings are noise present on both sides).
