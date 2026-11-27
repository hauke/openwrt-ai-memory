---
name: caldata-eeprom-short-read
type: subsystem
description: A firmware hotplug existence guard treats a partial EEPROM file as cached, while mt7915 rejects it by size
learned: openwrt/openwrt#26747, 2026-11-21
---

`head -c N` exits successfully at EOF even if the input contains fewer than N bytes. Reproduced with a five-byte input and N=4096. If redirected directly to the final firmware filename, the short output satisfies the Filogic `11-mt76-caldata` handler's top-level `[ -e /lib/firmware/$FIRMWARE ]` guard on later requests. The pinned mt76 source (0936617dc529, `mt7915/eeprom.c`, `mt7915_eeprom_load_default()`) rejects firmware shorter than the chip's EEPROM size. A file-existence check on the source handles a missing input, while successful extraction with the expected output size is what makes the resulting file usable.
