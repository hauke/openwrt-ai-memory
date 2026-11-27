---
name: probe-defer-after-genpd-attach-by-id
type: subsystem
description: genpd_dev_pm_attach_by_id() is not devm — a probe that returns -EPROBE_DEFER after it leaves a parent-less /devices/genpd:<i>:<dev> behind, so every retry fails with -EEXIST (driver usually maps it to -EINVAL) and the device never binds; only >1-domain nodes take that path; bmips enetsw = bcm6318/6328/6362
learned: openwrt/openwrt#25454, 2026-10-05
verified: git --git-dir=$HARNESS/linux.git show v6.18.52:drivers/pmdomain/core.c | grep -n 'genpd:%u:%s'; grep -n 'genpd_dev_pm_attach_by_id' -r target/linux/*/files*/
---

`genpd_dev_pm_attach_by_id()` (`drivers/pmdomain/core.c`, same in 6.12 and 6.18)
`kzalloc`s a virtual device, names it `genpd:%u:%s` (index, `dev_name(dev)`), sets no
parent and `device_register()`s it. Nothing undoes that on probe failure except an
explicit `dev_pm_domain_detach()`. So a probe that defers *after* the attach loop
fails on the retry with `sysfs: cannot create duplicate filename
'/devices/genpd:0:<dev>'` → `-EEXIST`. A driver that does
`if (IS_ERR(pm)) return -EINVAL;` turns that into a permanent failure, and anything
that depends on the device (e.g. a DSA switch on its conduit) stays deferred for
good.

**Only multi-domain nodes are exposed.** `genpd_dev_pm_attach()` (called by
`platform_probe()` through `dev_pm_domain_attach()`) attaches a node with exactly
**one** `power-domains` entry and returns 0 for anything else. The core detaches
that single domain on probe failure (6.12: `platform_probe()` calls
`dev_pm_domain_detach()`; 6.18: `device_unbind_cleanup()` in `dd.c` does it). So a
single-domain or no-domain node survives a late defer. For bmips
`bcm6368-enetsw` that splits by SoC dtsi: bcm6318 (4× EPHY), bcm6328 (ROBOSW+EPHY)
and bcm6362 (ROBOSW+GMII_PADS) have >1 domain and are affected; bcm63268 (one domain)
and bcm6368 (none) are not. In-tree users of the helper:
`bcm6368-enetsw.c` and `pcie-bcm6328.c`, both under `target/linux/bmips/files/`.

**How to check a defer-propagation fix.** Before endorsing
`if (ret == -EPROBE_DEFER) return ret;`, read every line between the start of
probe and the new return. Anything not devm-managed there is either leaked or (as
here) makes the retry fatal: `genpd_dev_pm_attach_by_id`, `pm_runtime_enable` /
`pm_runtime_get_sync`, `clk_prepare_enable` on `of_clk_get` clocks. ed545519eeff
put the nvmem MAC guard after the genpd loop and took ethernet away from all 12
in-tree bcm6318/6328/6362 boards (main on 6.18 ≥ .45, 25.12 via 93ddab6e2b). The
remedy is to move the deferrable lookup ahead of the first non-devm step (#25454).

**The durable alternative is `devm_pm_domain_attach_list()`.** It exists in both
v6.12.108 and v6.18.52. With `.pd_flags = PD_FLAG_DEV_LINK_ON` it creates exactly
`DL_FLAG_STATELESS | DL_FLAG_PM_RUNTIME | DL_FLAG_RPM_ACTIVE` links, it propagates the
provider's own `-EPROBE_DEFER`, and devres detaches on failure. It returns `-EEXIST`
when `dev->pm_domain` is already set (the single-domain case above), so a
`num_pms > 1` guard is still needed.

See also [[nvmem-fixed-layout-is-a-layout-driver]] for why the MAC lookup defers on
every boot.
