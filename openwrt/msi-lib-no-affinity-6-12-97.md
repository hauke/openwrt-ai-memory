---
name: msi-lib-no-affinity-6-12-97
type: subsystem
description: 6.12.97 converted `pcie-mediatek.c` to the MSI parent-domain model while 6.12's `irq-msi-lib.c` still ignores `MSI_FLAG_NO_AFFINITY`, so the first MSI consumer NULL-derefs in `msi_domain_set_affinity` — 25.12-only, mt7622/mt7623/mt7629 + airoha en7523, *not* filogic, and `kernel/irq/msi.c` already carries the correct guard one function away
learned: openwrt/openwrt#25102, 2026-09-12
verified: git --git-dir=$HARNESS/linux.git show v6.12.108:drivers/irqchip/irq-msi-lib.c | sed -n '104,110p'   # unconditional info->chip->irq_set_affinity = msi_domain_set_affinity
---

A "boot crash since a 6.12 bump on mt7622" report is this, and the whole chain is
readable out of `linux.git` without building anything.

**The hole.** `v6.12.97` pulled `ba45c91a8c74` *("PCI: mediatek: Switch to
msi_create_parent_irq_domain()", mainline `e449cb9afc96`)* in as a
`Stable-dep-of:`. The converted `pcie-mediatek.c` declares
`MTK_MSI_FLAGS_REQUIRED = … | MSI_FLAG_NO_AFFINITY` and points
`msi_parent_ops.init_dev_msi_info` at `msi_lib_init_dev_msi_info`. But 6.12's
`drivers/irqchip/irq-msi-lib.c` predates `06526443a34c` (v6.16, "irqchip/msi-lib:
Honour the MSI_FLAG_NO_AFFINITY flag") and still does the unconditional

```c
info->chip->irq_set_affinity = msi_domain_set_affinity;
```

`mtk_msi_bottom_irq_chip` has no `.irq_set_affinity`, and
`msi_domain_set_affinity()` (`kernel/irq/msi.c`) calls
`parent->chip->irq_set_affinity(...)` with no NULL check — so `request_irq()` →
`irq_startup()` → `irq_setup_affinity()` → NULL deref, on the *first* MSI
consumer on the bus, whatever it is. mt7915e is only the usual first arrival.

**The 30-second self-check that settles it.** The same 6.12 tree already has the
correct condition one function away, on the legacy path —
`msi_domain_update_chip_ops()`, `kernel/irq/msi.c`:

```c
if (!chip->irq_set_affinity && !(info->flags & MSI_FLAG_NO_AFFINITY))
```

That is byte-identical to what `06526443a34c` adds to msi-lib, so "is the
backport's condition right?" needs no upstream reading. Note the flag always
survives into `info->flags`: msi-lib masks with `supported_flags` and *then* ORs
`required_flags` in.

**With the fix, nothing else breaks.** `irq_do_set_affinity()`
(`kernel/irq/manage.c`) returns `-EINVAL` when `chip->irq_set_affinity` is NULL,
and `irq_startup()` ignores `irq_setup_affinity()`'s return. Affinity is simply
unsupported, which is what the flag means.

**Blast radius on `openwrt-25.12` (6.12), which is wider than "mt7915e".** Any
MSI-using PCIe device behind `pcie-mediatek.c`: `mediatek/mt7622`,
`mediatek/mt7623`, `mediatek/mt7629`, and `airoha/en7523` + `an7581` + `an7583`
(all `CONFIG_PCIE_MEDIATEK=y`; airoha's `en7523.dtsi` binds
`"airoha,en7523-pcie", "mediatek,mt7622-pcie"`). **`mediatek/filogic` is not
affected** — at 6.12.108 `pcie-mediatek-gen3.c` still uses the legacy
`pci_msi_create_irq_domain()` and never reaches msi-lib. Released images are
clear too: `v25.12.5` ships 6.12.94, `v25.12.4` ships 6.12.87.

**Why `main` needs nothing.** mediatek/airoha/econet are all `KERNEL_PATCHVER:=6.18`
there (≥ v6.16 has the fix), and no `main` target still on 6.12 enables
`CONFIG_PCIE_MEDIATEK`. The other candidate consumer on `main`'s 6.12 is dwc via
`backport-6.12/906-v6.17-PCI-dwc-Switch-to-msi_create_parent_irq_domain.patch`,
but `908-3-v7.0-PCI-dwc-Enable-MSI-affinity-support.patch` deletes
`MSI_FLAG_NO_AFFINITY` from `DW_PCIE_MSI_FLAGS_REQUIRED` again — final state is
safe. So a 25.12-only kernel fix here is legitimate and there is genuinely no
`main` SHA to cherry-pick; the bot's missing-`(cherry picked from …)` error wants
a maintainer `[allow cherry-pick]`, not an author fix. See
[[new-device-support-normal-on-release-branch]] and
[[release-branch-all-targets-one-kernel]] for the general shape.

**Enumerating who else is exposed**, for any future msi-lib question:

```sh
L=$HARNESS/linux.git
git --git-dir=$L grep -l msi_lib_init_dev_msi_info v6.12.108 -- drivers/
# 6.12.108: only pcie-mediatek.c among PCI controllers; the rest are gic/mvebu/imx
# irqchips, and none of those set MSI_FLAG_NO_AFFINITY
```

Do not confuse this with [[mt76-mcu-skb-panic-not-kernel]]: that one is an
`skb_under_panic` inside the mt76 package and a kernel bump cannot cause it. This
one is a NULL deref that happens before the driver does anything, and a kernel
point release is exactly what caused it.
