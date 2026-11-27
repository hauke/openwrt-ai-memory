---
name: wifi-scripts-ucode-numeric-zero-falsy
type: subsystem
description: In wifi-scripts' ucode path every schema `number` option arrives as a ucode number, so `if (config.X)` drops an explicit 0 that the shell path's `[ -n "$X" ]` passed on (txpower 0 → `auto`, rts 0 dropped); plus a 30 s host ucode build to settle such expressions
learned: openwrt/openwrt#25479, 2026-10-11
verified: grep -n 'if (config\.\(txpower\|rts\|frag\))\|!= null' package/network/config/wifi-scripts/files-ucode/lib/netifd/wireless/mac80211.sh
---

**A numeric UCI option is a number by the time a wifi-scripts ucode handler sees it.**
It is converted twice. First netifd's `parse_attribute_list()` runs the `TYPE_INT` (5)
parser `+val` (`package/network/config/netifd/files/lib/netifd/utils.uc`). Then
`validate_value()` in `files-ucode/usr/share/ucode/wifi/validate.uc` applies
`value = +value` for schema type `number`. So `option x '0'` becomes the integer `0`,
which is falsy in ucode. A non-numeric value becomes `NaN`, which is falsy too.

**The shell handler (`files/lib/netifd/wireless/mac80211.sh`, and all of 24.10)
tests `[ -n "$x" ]`**, so it passes an explicit 0 through. Any `if (config.x)` in the
ucode port is therefore a candidate regression for a value where 0 means something.
In `setup_phy()` of `files-ucode/lib/netifd/wireless/mac80211.sh`:

- `txpower`: `0` gave `iw … set txpower auto`, i.e. maximum power (issue #22855,
  present in 25.12.x). The fix is `!= null`. The schema has no `default` for it, so
  unset still means `auto`. iw parses the level as mBm with `strtol(…,10)` +
  `*endptr`, so `fixed 000` is fine. mac80211 `ieee80211_set_tx_power()` rejects
  `FIXED` only for `mbm < 0 || mbm % 100`. A negative dBm value is therefore
  `-EOPNOTSUPP` on both paths.
- `rts`: `0` (RTS/CTS on every frame) is dropped, while nl80211 accepts any u32
  threshold. This is the same bug class, and was unfixed as of 2026-10-11.
- `frag`: `0` is dropped too, but harmlessly, because nl80211 rejects
  `frag_threshold < 256`.
- `distance` has schema `default: 0` and is passed unconditionally, so it is not
  affected.

Before calling a case like these "fixed", run the grep in `verified:`.

**Settle ucode semantics by running them; don't argue from JS.** A host ucode builds
from the sibling checkout in about 30 s with every module off:

```sh
mkdir -p "$SCRATCHPAD/ucode-build" && cd "$SCRATCHPAD/ucode-build"
cmake -S /home/hauke/openwrt/openwrt-harness/harness/repos/ucode -B . \
  -DFS_SUPPORT=OFF -DMATH_SUPPORT=OFF -DUBUS_SUPPORT=OFF -DUCI_SUPPORT=OFF \
  -DRTNL_SUPPORT=OFF -DNL80211_SUPPORT=OFF -DRESOLV_SUPPORT=OFF -DSTRUCT_SUPPORT=OFF \
  -DULOOP_SUPPORT=OFF -DLOG_SUPPORT=OFF -DSOCKET_SUPPORT=OFF -DZLIB_SUPPORT=OFF \
  -DDIGEST_SUPPORT=OFF -DDEBUG_SUPPORT=OFF -DIO_SUPPORT=OFF && make ucode
./ucode /path/to/test.uc
```

`'fixed ' + 0 + '00'` evaluates to `"fixed 000"`, and `'fixed ' + NaN + '00'` to
`"fixed NaN00"`. String concatenation with a number is left to right.

See also [[wifi-scripts-ucode-config-flow]] and [[netifd-ucode-device-set-type-strict]].
