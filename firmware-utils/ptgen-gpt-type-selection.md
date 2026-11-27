---
name: ptgen-gpt-type-selection
type: subsystem
description: ptgen carries the hexadecimal -t type across partitions and lets a named -T type override it for one GPT entry
learned: openwrt/firmware-utils#92, 2026-11-22
verified: >-
  git show upstream/master:src/ptgen.c | rg -n -e 'guid = GUID_PARTITION_BASIC_DATA' -e 'part->has_guid' -e 'parts\[part\]\.has_guid' -e 'type_to_guid_and_name\(type' -e 'type.*delcaration' -e 'type = \(char\)strtoul' -e 'guid_parse\(optarg' -e 'gen_gptable\(signature'
---

`ptgen -t HEX` selects the MBR type byte and supplies the numeric input
to the GPT type mapping. Each subsequent `-p` inherits it until a new
`-t` appears. Unknown numeric types map to Microsoft Basic Data in GPT.
A supported name passed to `-T` supplies the GPT type GUID for the next
partition and leaves the current `-t` value in effect for later entries.
`-G` supplies the disk GUID.
