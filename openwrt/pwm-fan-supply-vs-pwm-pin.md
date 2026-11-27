---
name: pwm-fan-supply-vs-pwm-pin
type: subsystem
description: with fan-supply + pwms, `echo 0 > pwm1` leaves the regulator powered — a fan that keeps spinning at pwm=0 means the PWM pin is wrong, not the supply
learned: openwrt/openwrt#24581, 2026-08-19
verified: git --git-dir=…/linux.git show v6.18:drivers/hwmon/pwm-fan.c | sed -n '103,124p;175,200p'
---

A board DTS that gives `pwm-fan` **both** a `fan-supply` regulator (a GPIO that
powers the fan) and a `pwms` line has two independent things that can be wired
wrong in the device tree, and one runtime test that separates them.

`pwm_fan_probe()` sets `ctx->enable_mode = pwm_disable_reg_enable`, and
`pwm_fan_enable_mode_2_state()` (`drivers/hwmon/pwm-fan.c:103-124`) maps that to
*"disable pwm, keep regulator enabled"*. So on `echo 0 > /sys/class/hwmon/hwmon*/pwm1`
→ `__set_pwm(0)` → `pwm_fan_power_off(ctx, false)` the driver sets duty 0 **and
leaves the supply GPIO asserted**. Therefore:

* PWM pin correct → the fan stops (or drops to its 0-duty speed).
* PWM pin wrong, supply correct → **the fan keeps running at full speed**, because
  nothing ever removed its power.
* Supply wrong → the fan never runs at all, at any value.

So "`echo 255` spins it, `echo 0` does not stop it" is the precise signature of a
correct `fan-supply` with a bogus `pwms` channel or pinmux group — which is the
failure a copy-pasted fan block produces, since the supply GPIO is usually
board-specific (and therefore edited) while the PWM channel is inherited from
whatever board was copied.

Caveats when asking an author for this test:

* It has to be judged by ear unless the DTS wires a tach (`interrupts` on the
  `pwm-fan` node giving `fan1_input`); most don't.
* `regulator-fixed` + `enable-active-high` is the usual way the supply GPIO is
  modelled in OpenWrt, whereas MediaTek vendor DTBs tend to export it as a
  `gpio-export` named `fan_switch` — same GPIO, different shape, so the vendor DTB
  is still usable evidence for *which* GPIO, just not for the DT form.

See also [[mt7987-target-conventions]] and [[cudy-oem-firmware-dtb]].
