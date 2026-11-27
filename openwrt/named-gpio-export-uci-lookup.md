---
name: named-gpio-export-uci-lookup
type: subsystem
description: A named UCI GPIO switch uses gpio-export,name as its sysfs device name
learned: openwrt/openwrt#26338, 2026-11-22
verified: git show upstream/main:target/linux/generic/hack-6.18/800-GPIO-add-named-gpio-exports.patch | sed -n '36,63p;129,139p'
---

The 6.18 OpenWrt GPIO export driver passes `gpio-export,name` to
`gpio_export_with_name()`. The sysfs device is named by that string or,
when the property is absent, `gpio<number>`. The DTS child name is used
as a fallback GPIO request label.

The nonnumeric branch of `package/base-files/files/etc/init.d/gpio_switch`
uses the UCI `gpio_pin` option in `/sys/class/gpio/${gpio_pin}/value` and
checks that the directory exists before writing. A DTS child named
`pcie` exporting `pcie_power` therefore requires `gpio_pin=pcie_power`
even when the UCI section is named `pcie`. The GPIO still takes its
initial DTS output level at probe.

See also [[gpio-export-output-is-raw]].
