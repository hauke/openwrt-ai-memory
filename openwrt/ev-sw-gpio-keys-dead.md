---
name: ev-sw-gpio-keys-dead
type: false-positive
description: CORRECTED — `linux,input-type = <EV_SW>` with a `BTN_*` code is DEAD only under the kernel's `gpio_keys.c`; on the 21 targets whose DEFAULT_PACKAGES carry `kmod-gpio-button-hotplug` (ramips, mediatek, ath79, …) it is the correct, working form, so check which driver the target binds before flagging it
learned: openwrt/openwrt#22485, 2026-08-18; re-verified on #24581, 2026-08-19; CORRECTED on #22141, 2026-09-06
verified: grep -rn 'kmod-gpio-button-hotplug' target/linux/*/Makefile (21 targets) + `CONFIG_KEYBOARD_GPIO is not set` in target/linux/generic/config-6.18 + package/kernel/gpio-button-hotplug/src/gpio-button-hotplug.c:162,270,492
---

**Which driver binds `compatible = "gpio-keys"` decides everything, and the
earlier version of this note only looked at the kernel one.** Establish the
target's driver first:

```sh
grep -n 'button-hotplug' target/linux/<t>/Makefile          # DEFAULT_PACKAGES
grep -rn 'CONFIG_KEYBOARD_GPIO=y' target/linux/              # zynq, at91/sama5, layerscape/armv8_64b only
```

### The common case: `gpio-button-hotplug` — `EV_SW` works, do not flag it

21 target `Makefile`s put `kmod-gpio-button-hotplug` in `DEFAULT_PACKAGES`
(ramips, mediatek, ath79, …), and `CONFIG_KEYBOARD_GPIO` is `not set` in
`target/linux/generic/config-6.18`, so `drivers/input/keyboard/gpio_keys.c` is
not even built there. OpenWrt's own
`package/kernel/gpio-button-hotplug/src/gpio-button-hotplug.c` binds the node
instead, and it handles `EV_SW` deliberately:

* `:492` — probe accepts `button->type == 0 || EV_KEY || EV_SW`; anything else is
  `-EINVAL`.
* `:162` — an `EV_SW` event adds `TYPE=switch` to the uevent, which is what
  `/etc/rc.button/failsafe` tests to skip switches.
* `:270` — the "don't advertise unpressed buttons on initialization" early-out is
  guarded by `type == EV_KEY`, so **a switch reports its initial position at boot
  and a key does not**. That is the entire point of using `EV_SW` for a latch
  (battery-cover contact, slide switch) rather than a momentary button.

`BTN_0` is the *correct* code despite `EV_SW` normally pairing with `SW_*`:
`button_map[]` (`:76-105`) contains only `BTN_0..9` and `KEY_*`, and
`button_get_index()` returning `-1` fails probe. So no in-tree `EV_SW` node can
legally use an `SW_*` code — the 178 `EV_SW` nodes in 113 files are all
`BTN_*`/`KEY_*` **by necessity, not by mistake**.

### The narrow case: kernel `gpio_keys.c` — the original analysis still holds

Only where `CONFIG_KEYBOARD_GPIO=y` (zynq, at91/sama5, layerscape/armv8_64b) or
where `kmod-input-gpio-keys{,-polled}` is pulled in (ixp4xx, gemini, some airoha
devices). There `input_set_capability()` has refused `BTN_0` under `EV_SW` since
`409353cbe9fe` (v5.18) — `input_max_code[EV_SW] = SW_MAX = 0x11`, `BTN_0 = 0x100`
— printing `invalid code 256 for type 5`, dumping stack and leaving the bit
clear. And the *legacy* `package/kernel/button-hotplug` (an input handler, x86
only) drops non-`EV_KEY` at `button-hotplug.c:233`. On those targets the fix is
to drop `linux,input-type`.

**Do not carry the old conclusion across.** Dropping `linux,input-type` on a
`gpio-button-hotplug` target is a regression: the latch stops reporting its state
at boot and userspace loses `TYPE=switch`.

See also [[mt7987-target-conventions]], [[mt7621-board-dts-facts]].
