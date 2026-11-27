---
name: gpio-export-output-is-raw
type: subsystem
description: gpio-export,output is raw on main since 8f3285dbd0 and before 0ca78951739a. The interval between those commits used logical polarity.
learned: openwrt/openwrt#23604 2026-08-24; corrected in openwrt/openwrt#24832, 2026-08-30
verified: sed -n '/gpio_request_one/,/gpiod_direction_output_raw/p' drivers/gpio/gpiolib-legacy.c  (v6.12.103:55, v6.18.44:52); git branch -r --contains 0ca78951739a -> main/master only
---

`gpio-export,output = <N>` on a `GPIO_ACTIVE_LOW` line means different things
depending on the tree, so always check whether `0ca78951739a` ("kernel: use fwnode for
GPIO export driver", 2026-07-22) is in it. It is on **`main` only** — `openwrt-25.12`
and older never got it.

**Before `0ca7895` (and after the fix below): raw.** The driver did
`of_get_named_gpiod_flags()` → `devm_gpio_request_one()` → `gpiod_toggle_active_low()`.
`gpio_request_one()` in `drivers/gpio/gpiolib-legacy.c` calls
`gpiod_direction_output_raw(desc, !!(flags & GPIOF_OUT_INIT_HIGH))`, and the active-low
bit is installed on the descriptor only *afterwards*. So the initial level is
raw-polarity while every later sysfs read/write of the exported attribute is logical.
`output = <0>` + `GPIO_ACTIVE_LOW` really drives the pin low — **not** an inverted
default, do not report it as one.

**Between `0ca7895` and its fix: logical.** The rewrite passes
`GPIOD_OUT_HIGH`/`GPIOD_OUT_LOW`/`GPIOD_IN` to `devm_fwnode_gpiod_get_index()`, which
goes through `gpiod_configure_flags()` → `gpiod_direction_output()` — active-low
applied. Every `GPIO_ACTIVE_LOW` export flipped: `<0>` → raw HIGH, `<1>` → raw LOW.
Roughly 35 `<0>` and 36 `<1>` child nodes in-tree were affected across ath79, ramips,
mediatek, ipq40xx, lantiq, qualcommax.

**The fix** merged to main as `8f3285dbd0` and requests
with `GPIOD_ASIS` and calls `gpiod_direction_output_raw()` / `gpiod_direction_input()`
explicitly. `GPIOD_ASIS` is equivalent because `gpiod_configure_flags()` sets
`FLAG_ACTIVE_LOW` (6.12) / `GPIOD_FLAG_ACTIVE_LOW` (6.18) at the top and only then hits
the `if (!(dflags & GPIOD_FLAGS_BIT_DIR_SET)) return 0;` early exit. It comes with a
revert of `f1bf2d18` — the one DTS workaround for the regression that reached `main`.

Two things a review of this area can skip re-deriving:

- Since `0ca7895` the per-node loop bound is an open `while (true)` to `-ENOENT` rather
  than `name ? 1 : of_gpio_named_count()`, so a *named* child with several `gpios`
  entries would export them all under one name. **Zero** such nodes exist under
  `target/linux/` (scripted scan of every `.dts`/`.dtsi`), so it is moot.
- The 6.12 and 6.18 copies of `800-GPIO-add-named-gpio-exports.patch` are byte-identical
  in the `of_gpio_export_probe()` region; they differ only in the `gpiolib-sysfs.c`
  hunks.

21 mediatek board DTS use `gpio-export`, so the pattern recurs.

See also [[mt7987-target-conventions]], [[kernel-driver-compile-check-on-host]].
