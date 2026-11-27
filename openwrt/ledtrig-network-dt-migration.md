---
name: ledtrig-network-dt-migration
type: subsystem
description: OpenWrt's own "network" LED trigger takes family+flags from the LED's sysfs name when the DT node has no `family`/`mode`, and moving a LED from board.d to `linux,default-trigger` leaves a stale `system.led_<x>` that init.d/led re-applies over the DT trigger on upgrade-in-place
learned: openwrt/openwrt#23978, 2026-08-22
verified: sed -n '970,1080p' target/linux/generic/files/drivers/leds/trigger/ledtrig-network.c; grep -n 'json_get_keys keys led' package/base-files/files/bin/config_generate
---

`ledtrig-network` is an **OpenWrt-only** trigger, not an upstream one: source in
`target/linux/generic/files/drivers/leds/trigger/ledtrig-network.c`, installed by
`target/linux/generic/hack-<X.Y>/820-ledtrig-network-module.patch`, packaged as
`kmod-ledtrig-network` in `package/kernel/linux/modules/leds.mk`. It is added on
`main` by `2aa1185fb0` and on `openwrt-25.12` by `f191b85d2f` (shipped in
`v25.12.5`). `CONFIG_LEDS_TRIGGER_NETWORK` is `is not set` in
`target/linux/generic/config-<X.Y>`, so a device using it **must** list
`kmod-ledtrig-network` in `DEVICE_PACKAGES` — that line is required, not cosmetic.

**How `net_activate()` resolves what the LED does.** Three inputs, in this
precedence:

1. DT `mode` present → flags parsed strictly from it; family from DT `family` if
   present, else from the name. (`family`/`mode` are bare, unprefixed property
   names on the LED node — non-standard, but that is what the driver reads.)
2. Only DT `family` → that family, flags `link+tx+rx` unless the *name* ends in
   `-online` (then link-only).
3. Neither → both come from the LED name.

The name it parses is `strrchr(dev_name, ':') + 1`, i.e. the part after the last
colon of the composed class-device name. So a node with
`color = <LED_COLOR_ID_BLUE>; function = LED_FUNCTION_WLAN;` gives `blue:wlan` →
token `wlan` → `NET_TRIG_WLAN` with `link+tx+rx` — identical flags to
`ucidef_set_led_netdev` with its default `mode` of `"link tx rx"`. `parse_family_token()`
accepts exactly `lan` / `wan` / `wlan` (optionally `-online`); anything else falls
back to `wlan` with a `pr_warn`. Interfaces are auto-tracked by
`name_matches_type()`, which for wlan accepts `phyN`, `wlanN`, `wlN`, `athN`,
`raN`, `raiN` — so OpenWrt's default `phy0-ap0`/`phy1-ap0` names match without
any userspace wiring. See [[led-label-to-function-conversion]] for why the
composed name is `<color>:<function>`.

Being a module is fine: `led_trigger_register()` (`drivers/leds/led-triggers.c`)
walks `leds_list` and binds any LED whose `default_trigger` matches and which has
no trigger yet, so `AutoLoad,50` after `leds-gpio` still lands.

**The migration trap — and it is a real exception to
[[led-label-to-function-conversion]]'s "stale LED uci sections are inert".**
When a commit deletes a `ucidef_set_led_*` line from `board.d/01_leds` and adds
`linux,default-trigger` to the DTS instead, the LED itself still exists, so the
stale UCI section is **not** inert:

- `/etc/config/system` is a conffile (`package/base-files/Makefile`), preserved by
  sysupgrade.
- `/etc/board.json` is stripped (`sbin/sysupgrade`, `-e '\,^/etc/board.json$,d'`)
  and regenerated, but `config_generate` iterates `json_get_keys keys led` and
  only `delete`s the sections it is about to regenerate. There is no global purge
  of `config led` sections.
- With no board.json entry, `system.led_<x>` is neither regenerated nor removed,
  and `load_led()` still applies it because its `[ -e /sys/class/leds/<sysfs>/brightness ]`
  guard passes. At `START=96` it writes the old trigger over the DT one.

So on upgrade-in-place the DT trigger is silently overridden until `firstboot` or
`uci delete system.led_<x>`. Worth one informational line in a review — more so on
a release branch than on `main` — never a blocker, and never a finding *against* a
backport, since the behaviour comes from the upstream commit.
