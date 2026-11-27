---
name: device-alt-is-titles-only
type: subsystem
description: `DEVICE_ALT<N>_VENDOR/MODEL/VARIANT` feeds only `DEVICE_ALT<N>_TITLE` and the image-info JSON env — it never touches `SUPPORTED_DEVICES`, `DEVICE_DTS` or image filenames
learned: openwrt/openwrt#24681, 2026-08-22
verified: grep -n 'ALT' include/image.mk | grep -v '_TITLE = \|_VENDOR :=\|_MODEL :=\|_VARIANT :='
---

An "add `<other name>` as an alternative name for `<device>`" commit is metadata only.
In `include/image.mk` the `DEVICE_ALT<N>_*` variables appear in exactly three places:
the `DEVICE_ALT<N>_TITLE = $$(DEVICE_ALT<N>_VENDOR) $$(DEVICE_ALT<N>_MODEL)…`
definitions, their `:=` initialisers in `Device/Default`, and the environment handed to
the image-info JSON generator. Nothing else reads them.

Consequences worth stating in a review instead of guessing at:

- It **cannot** change sysupgrade compatibility: `SUPPORTED_DEVICES` defaults from the
  device name (`$(subst _,$(comma),$(1))`) and is untouched.
- It **cannot** rename an image or pick a different DTS.
- So such a commit is safe to backport on its own, and needs no `DEVICE_COMPAT_VERSION`
  bump.

Six slots exist (`ALT0`–`ALT5`). Convention in a device recipe is to place the
`DEVICE_ALT0_*` block directly after `DEVICE_VARIANT`; `mt7621.mk` alone has 28
recipes using it.

The Firmware Selector indexes every entry from `getModelTitles(profile.titles)`
against the same profile in [www/js/models.js](https://github.com/openwrt/firmware-selector-openwrt-org/blob/main/www/js/models.js#L150).
The title variables also feed the local image profile dump. `Device/Dump` emits
another display entry for the same profile ID for each populated ALT title
(`include/image.mk`, checked in openwrt/openwrt#26853).

For the bcm53xx ASUS RT-AC68U profile, the RT-AC66U B1 alias precedent
(`ba2d4021199b`) records the CFE version, NVRAM product and board identifiers,
and on-device boot, Ethernet and sysupgrade results in its commit message.

The FCC [test report 1620192R-RFUSP57V00-A](https://fcc.report/FCC-ID/MSQ-RTAC68U/2984724.pdf)
lists RT-AC68U, RT-AC68R, RT-AC68RW, RT-AC68W and TM-AC1900 under MSQ-RTAC68U.
ASUS's [US advisory](https://www.asus.com/us/content/asus-product-security-advisory/)
routes RT-AC68U_WHITE and RT-AC68W to the same support page.
