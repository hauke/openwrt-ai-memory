---
name: led-label-to-function-conversion
type: subsystem
description: Converting a gpio-leds node from `label` to `function`/`color` keeps the sysfs name `<color>:<function>`, so hardcoded board.d strings still match; and stale LED uci sections that survive sysupgrade are inert
learned: openwrt/openwrt#24771, 2026-08-19
verified: dtc round-trip of vr9_avm_fritz5490.dts before/after + `git --git-dir=$LINUXGIT show v6.12.103:drivers/leds/led-core.c`
---

`.github/llm-review-rules.md` requires `label = "<color>:<function>"` to become
`color = <LED_COLOR_ID_*>` + `function = ...`. The question that follows every
such conversion — *does the hardcoded `"green:foo"` in `board.d/01_leds` still
match?* — has a fixed answer, so stop re-deriving it.

**The sysfs name is unchanged.** `led_compose_name()` (v6.12.103
`drivers/leds/led-core.c`, the `else if (props.function || props.color_present)`
branch) builds `"<color>:<function>"`, prefixing `devicename` only when
`init_data->devname_mandatory`. `leds-gpio.c` does
`struct led_init_data init_data = {};` and sets **only** `.fwnode`, so both
`devicename` and `devname_mandatory` are unset for every `compatible = "gpio-leds"`
node. `led_colors[LED_COLOR_ID_GREEN] == "green"`. Net: `label = "green:fiber"`
and `function = "fiber"; color = <LED_COLOR_ID_GREEN>;` produce the identical
class-device name. A `function-enumerator` would append `-N`.

The shell side agrees: `get_dt_led()` in
`package/base-files/files/lib/functions/leds.sh` tries `label`, then `chan-name`,
then `get_dt_led_color_func()` (which reassembles `<color>:<function>`), then the
node name. So aliased LEDs survive the conversion too.

There is **no** `LED_FUNCTION_FON` or `LED_FUNCTION_FIBER` in
`include/dt-bindings/leds/common.h`; the plain-string `function = "fon";` fallback
is correct and already used by `vr9_avm_fritz736x.dtsi`.

**Stale LED uci sections after sysupgrade are inert — do not raise them as a
regression.** `sbin/sysupgrade` strips `/etc/board.json` from the kept-files list
(`-e '\,^/etc/board.json$,d'`), so `lib/preinit/82_config_generate` regenerates it
and re-runs `config_generate` on first boot; the new `system.led_*` section is
created. But `/etc/config/system` *is* preserved and `generate_led()` only
`delete`s the sections it regenerates, so sections for LEDs a commit removed stay
behind. They do nothing: `load_led()` in `package/base-files/files/etc/init.d/led`
wraps its whole body in `[ -e /sys/class/leds/${sysfs}/brightness ]`. Worth one
informational line in a review, never a blocker or a request for a migration
script.

**Exception — the guard only saves you when the LED itself is gone.** If the LED
survives and only its `board.d` line is removed (migrating it to a DT
`linux,default-trigger`), `[ -e /sys/class/leds/${sysfs}/brightness ]` passes, the
stale section *is* applied at START=96, and it overrides the DT trigger until a
config reset. See [[ledtrig-network-dt-migration]].

### Changing the LED function string

Changing the function string at the same time changes the sysfs name.
For an LED that survives with a new name, a board-specific
`/etc/uci-defaults/04_led_migration` can preserve saved LED settings.
The Archer AX23 v1 migration at `1c38e947df` uses suffix-anchored tuples
`:wifi2g$=:wlan-2ghz` and `:wifi5g$=:wlan-5ghz`. I ran the native shell
helpers with UCI at the tree's pin against a scratch `system` config.
It committed only the renamed sysfs options, preserved existing triggers
and unrelated LEDs, and a second run left the file byte-identical.

For isolated CLI tests, `uci -c <config-dir> -C <override-dir> -t <save-dir>`
keeps the config and deltas in scratch and allows commits. UCI
`66127cd76c5d` sets `CLI_FLAG_NOCOMMIT` when invoked with `-P`, which
leaves deltas in place even though `uci commit` exits successfully.
