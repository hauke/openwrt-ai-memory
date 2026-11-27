---
name: block-partition-nvmem-legacy-vs-gpt
type: convention
description: `block { compatible = "block-device"; partitions { … } }` is the LEGACY block-partition nvmem form OpenWrt wants boards migrated off; the upstream form is `partitions { compatible = "gpt-partitions"; }` directly under the `mmc-card` node — 23 in-tree files still use the old one, 3 use the new one
learned: openwrt/openwrt#23604, 2026-08-24
verified: head -12 target/linux/generic/hack-6.18/499-LEGACY-block-partitions-populate-fwnode.patch
---

Two different kernel mechanisms turn an eMMC/SD partition into an nvmem provider,
and a board DTS picks one by its node shape.

**Legacy (OpenWrt hack).**

```dts
card@0 {
	compatible = "mmc-card";
	reg = <0>;
	block {
		compatible = "block-device";
		partitions {
			block-partition-factory { partname = "factory"; … };
		};
	};
};
```

Served by `target/linux/generic/hack-<X.Y>/499-LEGACY-block-partitions-populate-fwnode.patch`,
whose `find_partition_fwnode()` does `device_get_named_child_node(disk_to_dev(...),
"partitions")` and matches children on `uuid` / `partname` / `partno` against
`bdev->bd_meta_info`. Its header says verbatim: *"REMOVE THIS PATCH ONCE ALL TARGETS
ARE USING LINUX 6.12 AND ALL BOARDS HAVE MIGRATED TO UPSTREAM DT BINDINGS."*

**Upstream-bound.**

```dts
card@0 {
	compatible = "mmc-card";
	reg = <0>;
	partitions {
		compatible = "gpt-partitions";
		block-partition-env { partname = "ubootenv"; … };
	};
};
```

Served by `pending-<X.Y>/453-partitions-efi-allow-assigning-partition-Device-Tree.patch`;
`find_partition_of_node()` in `block/partitions/efi.c` gates on
`of_device_is_compatible(partitions_np, "gpt-partitions")` and matches `uuid` /
`partname`. GPT only, by construction.

Both work at 6.18. Counted at 2026-08-24:

```sh
grep -rl 'compatible = "block-device"'   target/linux/*/dts/ target/linux/*/files*/ | wc -l   # 23
grep -rl 'compatible = "gpt-partitions"' target/linux/*/dts/ target/linux/*/files*/ | wc -l   # 3
```

So **precedent points at the legacy form**, which is exactly why counting it is not the
answer here: the three on the new form are `mt7987a-bananapi-bpi-r4-lite-{sd,emmc}.dtso`
and `mt7981b-gatonetworks-gdsp-sd-boot.dtso`. For a *new* board, ask for the
`gpt-partitions` shape and cite the bpi-r4-lite SD overlay; for an existing board, the
legacy form is not a defect.

The bpi-r4-lite SD overlay also shows the companion idiom — a labelled partition plus
`&{/chosen} { rootdisk-sd = <&sd_rootfs>; }` — instead of a hardcoded
`root=PARTLABEL=…` in `bootargs`.

See also [[mt7987-target-conventions]] and [[nvmem-fixed-layout-is-a-layout-driver]].
