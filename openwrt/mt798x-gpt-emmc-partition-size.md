---
name: mt798x-gpt-emmc-partition-size
type: subsystem
description: The generic filogic mt798x-gpt emmc recipe starts production at 64 MiB and sizes it to CONFIG_TARGET_ROOTFS_PARTSIZE, which defaults to 448 MiB on MediaTek.
learned: openwrt/openwrt#26816, 2026-11-22
verified: sed -n '61,81p' target/linux/mediatek/image/filogic.mk; sed -n '351,356p' config/Config-images.in
---

The `mt798x-gpt emmc` image recipe uses `ptgen` to emit the primary
GPT. Decoding the generated table at the target default gave these
ranges in 512-byte LBAs:

| Index | GPT name | First LBA | Last LBA |
| --- | --- | ---: | ---: |
| 1 | ubootenv | 8192 | 9215 |
| 2 | factory | 9216 | 13311 |
| 3 | fip | 13312 | 21503 |
| 4 | recovery | 24576 | 90111 |
| 5 | production | 131072 | 1048575 |

The primary GPT artifact is 17,408 bytes (34 sectors). At the target
default, production is 469,762,048 bytes (448 MiB) and the exclusive disk
offset of its end is 512 MiB. Capacity checks for a stand-alone FIT
written to that partition use the partition length. The starting offset
only enters the calculation for an image containing the preceding disk
regions.
