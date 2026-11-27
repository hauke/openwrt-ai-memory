---
name: mt7621-dtsi-stable-across-kernel-gap
type: subsystem
description: ramips `mt7621.dtsi` differs between openwrt-25.12 (6.12) and main (6.18) only in SoC peripherals — the whole `ethernet`/DSA subtree is byte-identical, so an mt7621 board DTS backport needs no dtsi adaptation
learned: openwrt/openwrt#24681, 2026-08-22
verified: git diff upstream/openwrt-25.12:target/linux/ramips/dts/mt7621.dtsi upstream/main:target/linux/ramips/dts/mt7621.dtsi
---

`target/linux/ramips` runs **6.12 on openwrt-25.12 and 6.18 on main**, which makes a
board-DTS backport look risky. It is not, for the part that usually matters: the entire
`ethernet@1e100000` subtree — `gmac0`/`gmac1`, `mdio-bus`, `switch@1f`, its `mdio`
`ethernet-phy@0..4` (including `interrupts` on phy 1–4 and `eee-broken-*` on all five),
and `ports/port@0..4,6` with the OpenWrt-only `label` property — is byte-identical
between the two branches.

The differences are all SoC peripherals a board DTS rarely overrides:

| node | 25.12 (6.12) | main (6.18) |
|---|---|---|
| `uartlite{,2,3}@…` | `uartlite@c00` etc. | renamed `serial@c00`; uart1 gains `pinctrl-0 = <&uart1_pins>` |
| `mmc@1e130000` | `reg = <… 0x4000>` | `0x8000` |
| `xhci@1e1c0000` | `mediatek,mt8173-xhci` | `mediatek,mtk-xhci` + `phys` into a new `usb_phy: t-phy@1e1d0000` |
| `interrupt-controller@1fbc0000` | `reg = <… 0x2000>` | `0x20000` |
| `crypto@1e004000` | `mediatek,mtk-eip93` | `inside-secure,safexcel-eip93ies` |
| `ethernet@1e100000` | `reg = <… 0x10000>` | `0xe000` |

So the check for an mt7621 DTS backport is cheap: diff the two dtsi revisions, then
compile the board DTS against **both** trees (`git archive <rev>
target/linux/ramips/dts | tar x`, then the recipe in [[dts-compile-headers-only]] with
the 6.12 tag) and diff the decompiled `ethernet@1e100000` subtrees. Only phandle
numbering should move. Board-level features are present on both branches too:
`bootargs-override` via `ramips/patches-6.12/314-MIPS-add-bootargs-override-property.patch`
and `denx,uimage` via generic `mtdsplit_uimage`.

Worth knowing alongside: kernel CI on such a PR builds *ramips/mt7620*, not mt7621, as
soon as the PR also touches something outside `target/linux/ramips/` — see
[[ci-builds-one-subtarget-per-target]] — so the local compile is the only coverage the
new DTS gets.
