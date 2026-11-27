---
name: ath9k-gpio-controller-led-path
type: subsystem
description: ath9k patch 548 registers a gpio-controller and returns before creating its default LED; patch 530 also carries brightness power-management wrappers
learned: openwrt/openwrt#26144, 2026-10-31
verified: replay mac80211 Build/Patch directories against backports-7.2.tar.zst at a516fe3151ab and 5d4b8b83130f; inspect drivers/net/wireless/ath/ath9k/gpio.c
---

With patch 548, `ath_init_leds()` checks `gpio-controller`, registers the GPIO
chip, and returns before default-LED creation. In the base series, the
`gpiod_get()` in `ath_add_led()` therefore does not reserve a default LED on
that initialization path. Its matching cleanup is inside the LED-list loop;
GPIO-chip unregistration is outside that loop.

The assembled base's `ath_create_gpio_led()` is called only from default-LED
initialization and the debugfs gpio_led writer. It zero-allocates the object
and does not set `default_state`, making patch 547's ON branch unreachable.

Patch 530 also wraps brightness writes in `ath9k_ps_wakeup()` and
`ath9k_ps_restore()`; pristine backports 7.2's callback lacks those calls.
Deleting the list patch therefore changes power-management behavior too.
This observation alone does not establish a hardware failure.
