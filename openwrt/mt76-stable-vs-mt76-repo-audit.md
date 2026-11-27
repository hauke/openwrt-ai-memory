---
name: mt76-stable-vs-mt76-repo-audit
type: tooling
description: To find which Linux-stable mt76 fixes a branch's `package/kernel/mt76` pin lacks, match each stable commit against a bare clone of openwrt/mt76 by title and by `patch-id --relative`, then `merge-base --is-ancestor` the hit against the pin. Two traps: cross-tree commits are split under other titles in mt76, and mainline sometimes changes a patch on the way in (or folds an mt76 follow-up into it). Title-only drops must pass a line-level parity sweep against vB. Also: MT7922 firmware comes from the mt76 package, not linux-firmware.
learned: openwrt/openwrt#25516 follow-up, 2026-10-03; parity sweep on #25567, 2026-10-06; bump-vs-patches count on #25567 round 2, 2026-10-07
verified: git --git-dir=mt76.git rev-list --merges --count 39c960c3ada5..master   # 0, linear
---

**Recipe.** `git clone --bare https://github.com/openwrt/mt76` takes about 14 s.
Search `master` plus `pending`. `pending` holds stable-bound fixes that are not
on master yet: 3 of 170 on 2026-10-03.

- Stable side:
  `git log -p --format='commit %H' --relative=drivers/net/wireless/mediatek/mt76/ <range> -- drivers/net/wireless/mediatek/mt76/ | git patch-id --stable`.
- mt76 side: `git log -p --format='commit %H' master pending | git patch-id --stable`.
  The repo root is the driver directory, so the two sets of patch-ids compare
  directly.
- Normalise titles: lowercase, strip `wifi: `.
- For v6.18..v6.18.53, 145 of 167 hits agreed on both title and patch-id. The
  22 title-only hits were stable context adaptations.

The run took 5 s. The script that did it was saved next to that review as
`out/openwrt/mt76-stable-vs-mt76-repo.py`.

**Trap 1: cross-tree commits.** A mainline commit touching mac80211 and mt76
together appears in mt76 as a separate mt76-only commit with a different
title. Neither title nor patch-id matches it. Example: stable `06e769dddcbe`
"mac80211: always free skb on ieee80211_tx_prepare_skb() failure" corresponds
to mt76 `d2b1e1aa` "do not free skb on ieee80211_tx_prepare_skb failure". For
every MISSING hit, check the touched mt76 file's `git log` before calling it
missing.

**Trap 2: mainline can be stricter than mt76.** A title match is not proof of
equal code. mt76 `ee84094d71ba` checks `IEEE80211_MIN_ACTION_SIZE + 1`, but
mainline `4e10a730d1b5` (same title) checks `+ 1 + 1 + 2`. Compare the
changed-line sets of title-only matches, in both directions. The "context
adaptation" reading of title-only hits is not safe. On #25567 (v6.18..v6.18.55
against the 25.12 pin), 3 of the 11 title-only matches were in the pin in a weaker
form:
- connac2 ADDBA `+ 1`.
- `e54c6440114d`: mainline folded in mt76's later fix `0c1dedac`, so the pin's
  same-titled `66fea566` lacks it.
- `6e9207ac476c` NPU: mainline has `u32 _val = 0` in `Q_READ`, i.e. mt76's later
  `5c94494f`.

The pattern: mainline squashes an mt76 follow-up into the commit it fixes, so the
follow-up never shows up as its own stable commit.

The full connac2 ADDBA bound does exist in mt76 under another title: "wifi: move
action code from per-type frame structs" (`d49721c2` master, `6ff9f07c` pending,
2026-08), using `IEEE80211_MIN_ACTION_SIZE(addba_req.capab)`. It needs the 7.x
macro that takes an argument; 6.18.55's has none. So a 6.18-based pin needs the
one-line `+ 1 + 1 + 2` instead.

Before answering "is X in the pin?", read the line in the pin itself:
`git --git-dir=mt76.git show <pin>:<file> | grep …`.

**Parity sweep for a stable-derived patch series** (about 5 s, and the check
that found the 3 above). Apply the series to the pin tarball. Extract vB with
`git archive vB drivers/net/wireless/mediatek/mt76 | tar -x --strip-components=5`.
Then, per stable commit in vA..vB, list:
- `+` lines that vB has and the patched tree lacks;
- `-` lines that vB dropped and the patched tree still has.

Normalise whitespace and match per file. Every hit is either an explained
divergence (pin code newer or refactored, Kconfig) or a lost fix.
Script: `out/openwrt/mt76-stable-parity-sweep.py <linux.git> vA vB <patched> <vB-tree>`.

`git format-patch vA..vB -- <path>` numbering, kept with gaps, maps `NNNN` to the
Nth line of `git log --reverse --no-merges vA..vB -- <path>`. That makes a dropped
or swapped patch provable per index.

**Not applicable by construction.** Kbuild/Kconfig-only stable fixes (e.g.
`MT76_NPU` tristate dependency tracking) do nothing in OpenWrt's out-of-tree
build. `package/kernel/mt76/Makefile` sets `CONFIG_MT76_NPU=y` and
`-DCONFIG_MT76_NPU` itself, and only for `airoha_an7581`.

**MT7922 firmware source.** `kmod-mt7922-firmware` installs
`$(PKG_BUILD_DIR)/firmware/WIFI_RAM_CODE_MT7922_1.bin` from the **mt76**
package, which has not changed since 2024-01-16 and has CLC indices `[0, 0]`.
linux-firmware 20260810 and later carry `[0, 0, 3, 3]`. A CLC parse
(connac2 trailer → region with `feature_set & 0x40` and `type == 2` → records
`<u32 len, u8 idx>`) is about 20 lines of Python.

The index bound depends on the tree:

| Tree | `MT792x_CLC_MAX_NUM` | CLC validation |
|---|---|---|
| mt76 master | 4 (`REGD` = 3) | yes |
| 25.12 pin `39c960c3ada5` | 3 | none |
| v6.18.53 | 3 | yes, so it needs the "skip unknown CLC" follow-up |

**"Just bump mt76 instead" — what a bump buys on 25.12.** main's last mt76 pin
before mac80211 7.2 was `59676919` (2026-07-01). It was set by `638a1927b1`; main moved
to mac80211 7.2 in `bf44cb5fb0` (2026-08-31). The pin after that, `be5ce791`
(2026-09-01), needs the 7.x mac80211 API.

The v6.18..v6.18.55 mt76 fixes mostly landed in mt76 after July. Of the 97 patches in
#25567, only 27 are ancestors of `59676919` by patch-id or title. A 2026-07-01 bump
would add 94 commits after `39c960c3` and still leave 70 patches to carry.

Check the same for any candidate pin by running the ancestry loop above with
`--is-ancestor <cand>` in place of the pin.

See also [[mac80211-backports-stable-status-check]], [[mac80211-backports-bump-verification]].
