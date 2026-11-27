---
name: mt7986-eeprom-and-precal
type: subsystem
description: MT7986 mt76 consumes a 4096-byte EEPROM and loads optional precal separately when byte 0x19a requests it
learned: openwrt/openwrt#26747, 2026-11-21
---

In mt76 0936617dc529, MT7986 uses the 4096-byte size in `mt7915_eeprom_size()`. All five bundled MT7986 reference EEPROMs are exactly 4096 bytes. `mt7915_eeprom_load_precal()` separately checks byte 0x19a in flash mode and reads the payload through DT MTD at offset 0x1010 relative to the EEPROM or through a NVMEM cell named `precal`. For MT7975 the requested buffer is (54 + 300) * 1024 + 16 bytes, matching the Buffalo WSR-6000AX8 separate cell. With a nonzero flag and unavailable payload the loader logs `missing precal data`, clears `dev->cal`, and the initialization caller continues. Both group and TX DPD application are guarded by `dev->cal`, so successful association does not verify precal loading.

A factory-reset boot log can establish that the real extraction path ran. In [the EX820v log](https://github.com/openwrt/openwrt/pull/26747#issuecomment-7077833208), the direct firmware lookup misses, the sysfs fallback requests the dual-MT7975 file, `misc_ro` attaches read-only and detaches, and both radio LEDs register. The recorded sequence contains no `missing precal data` warning. A log from a normal boot can instead use a cached overlay file and omit the extraction sequence.
