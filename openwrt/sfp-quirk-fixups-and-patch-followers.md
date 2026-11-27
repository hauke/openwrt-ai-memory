---
name: sfp-quirk-fixups-and-patch-followers
type: subsystem
description: `sfp_fixup_ignore_hw()` (and so `sfp_fixup_potron`) only masks the hardware pin, so a module advertising soft RX_LOS/TX_FAULT still gets that signal polled from the diagnostics page and only `sfp_fixup_ignore_los/_tx_fault` silence it; plus which in-tree patches touch `drivers/net/phy/sfp.[ch]` and must be refreshed after a new SFP backport
learned: openwrt/openwrt#25593, 2026-10-12; 6.6/24.10 follower set + dead hack-6.6/790 on #25592, 2026-10-22
verified: grep -n 'state_ignore_mask\|state_hw_mask &=\|SFP_ENHOPTS_SOFT_RX_LOS' drivers/net/phy/sfp.c   # in a tree assembled from v6.18.54 + generic patches
---

**Two different "ignore" mechanisms in `sfp.c`, and quirk entries pick one:**

- `sfp_fixup_ignore_hw(sfp, mask)` does `state_hw_mask &= ~mask`. Only the GPIO is
  dropped. `sfp_soft_start_poll()` then computes
  `state_soft_mask = ~state_hw_mask & ~state_ignore_mask & mask`, where `mask` gains
  `SFP_F_LOS` if the EEPROM has `SFP_ENHOPTS_SOFT_RX_LOS`. So for a module that
  implements soft LOS, masking the pin moves LOS to the diagnostics page rather than
  ignoring it. `sfp_fixup_potron` (TX_FAULT|LOS + `T_START_UP_BAD_GPON`) is this kind.
- `sfp_fixup_ignore_los()` / `sfp_fixup_ignore_tx_fault()` set `state_ignore_mask`.
  These are the only writers of that mask (6.18 assembled `sfp.c`: lines 377/385), and
  they suppress the signal from both sources. `sfp_fixup_nokia` = long startup +
  ignore_los.

So when a GPON/XGS-PON ONT stick gets "the potron fixup" and its link stays down
without fibre (state machine parked in `SFP_S_WAIT_LOS`), check the module's
enhanced-options byte for soft RX_LOS before blaming anything else. An upstream
follow-up of exactly that shape, "net: sfp: ignore soft LOS on FS XGS-SFP-ONT-MACI"
(`20261004114408.754312-1-yago@yago.blog`, `Fixes: 03fa69146f2f`), was unmerged as of
2026-10-08.

Since `f53167e29b8e` (v7.3-rc1) a quirk can match the PN as a prefix
(`SFP_QUIRK_F_PREFIX`, `part_prefix_match`). The vendor is still matched exactly. Every
`SFP_QUIRK*` macro uses designated initialisers, so a new `struct sfp_quirk` field
defaults to 0 for every existing entry.

**Follower set on `main` (2026-10-12)** for `drivers/net/phy/sfp.[ch]`, in apply order.
A new backport numbered before these shifts every one of them:

- 6.18: `backport-6.18/710-01`, `711`, `755`; `pending-6.18/750` (QINIYEK), `751`
  (TP-LINK SM410U), `752` (LED triggers, since `60043441a0`);
  `realtek/patches-6.18/705`, `706-01`, `706-02`, `714`. No other target, no `hack-6.18`,
  and no `files*/` overlay carries an `sfp.c`.
- 6.12: only `backport-6.12/755` and `pending-6.12/750`.
- 6.6 (`openwrt-24.10`, checked 2026-10-22 on #25592): `backport-6.6/785-01`…`785-05`
  (the SFP series; a new SFP backport takes the next `785-NN`), `hack-6.6/790`,
  `realtek/patches-6.6/710` and `714`. CI really compiles `sfp.c` here, because
  `CONFIG_SFP=y` is built in on mvebu and all four realtek subtargets, and CI builds
  `mvebu/cortexa53` and `realtek/rtl838x`.
  **`hack-6.6/790` (OEM SFP-GE-T ignore TX_FAULT) has been dead since v6.6.36.** Stable
  `2f037b28a7bf` appends the identical `SFP_QUIRK_F("OEM", "SFP-GE-T",
  sfp_fixup_ignore_tx_fault)` and `sfp_lookup_quirk()` returns the first match.
  `main` replaced the hack in `ff802ccc44`, which never reached 24.10.
  v6.6.160 contains the Hisense/HSGQ quirk (`5a2b9cc53719`), and on it `785-04`
  hunk 3 and `790` fail at `-F0`. That refresh is needed whether or not a
  `785-06` was merged.

The quirk table spans roughly lines 515–640. It lies ahead of every realtek hunk and of
752's hunks 4–7 (2000+), so inserting N lines into it offsets all of those by N. 752's
first three hunks (lines 6–340) sit before the table and do not move, and `750`/`751`
move only if the insertion lands above their quirk lines. No patch on `main` touches `sfp.h` (checked 2026-10-12), so a struct change there
has no followers.
`make target/linux/refresh` must be run with a `realtek` config as well, because its
four patches are only refreshed when realtek is the selected target.

```sh
for f in $(git ls-tree -r --name-only upstream/main target/linux | grep -E '(backport|pending|hack|patches)-6\.1[28]/'); do
  git show upstream/main:$f | grep -qE '^\+\+\+ b/drivers/net/phy/sfp\.[ch]' && echo $f; done
```

See [[kernel-patch-apply-check-without-buildroot]] for the replay, and
[[quilt-refresh-hunk-header-context]] for why a `git format-patch` backport is itself
rewritten by the refresh.
