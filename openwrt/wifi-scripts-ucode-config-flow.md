---
name: wifi-scripts-ucode-config-flow
type: subsystem
description: In wifi-scripts' ucode path, `band` is normalised for both handlers but `hw_mode` is set only by hostapd.uc, and the STA path consumes the device config before hostapd computes it
learned: openwrt/openwrt#24586, 2026-08-16 (corrected 2026-08-17; outcome added from #24762, 2026-08-20)
verified: grep -rn "parse_encryption\|set_device_defaults\|supplicant.generate\|hostapd.setup\|validate('device'" package/network/config/wifi-scripts/files-ucode/
---

`band` and `hw_mode` are not interchangeable in
`package/network/config/wifi-scripts/files-ucode/`, and which one a shared helper
tests decides whether it works for AP only or for AP + STA/mesh/adhoc.

**`band` is normalised for both handlers, early.** `setup()` in
`files-ucode/lib/netifd/wireless/mac80211.sh` (ucode source, despite the `.sh` name) derives `band` from the legacy `hwmode` option
and then `delete config.hwmode` (~:185-204), before `validate('device', config)`
(~:206) and before either handler runs. After that block `band` is always one of
`2g`/`5g`/`6g`/`60g` — its `default:` arm assigns `'2g'`.

**`hw_mode` is a hostapd output, not an input.** It is computed from `band` by
`set_device_defaults()` in `hostapd.uc` (~:23, called from `generate()` ~:507,
reached from the exported `setup()`). `supplicant.uc` never assigns it, so on the
STA path it is whatever the user typed in UCI, or undefined.

**Dispatch order makes that unfixable from hostapd.uc.** In that same `setup()`,
`supplicant.generate()` is called inside the per-interface loop (~:260) and
`hostapd.setup(data)` only afterwards (~:311) — both against the same in-process
`data` object. The STA path therefore reads the device config ~50 lines *before*
`hw_mode` exists. `supplicant.setup()` is not the consumer; it only does the ubus
`config_set`.

**`iface.parse_encryption(config, dev_config, phy_features)`**: `config` is the
*wifi-iface* config, `dev_config` the *device* config. `ap.uc` passes `data.config`;
`supplicant.uc` passes `data`, which is `data.config` forwarded through
`setup_sta(data.config, interface.config)`. `hw_mode` is not a wifi-iface schema
property at all, so `config.hw_mode` there is always undefined — a dead branch.

**Writing `hw_mode` earlier is blocked by the schema.** Its enum is
`["11a","11b","11g","11ad"]` in `usr/share/schema/wireless.wifi-device.json`, and
`validate_value()` in `validate.uc` calls `abort()` → `log(); die();` on an enum
miss. Assigning the normalised `'ad'` before `validate('device', config)` kills
wifi setup. Note also that `mac80211.sh` inspects only the alias spelling `hwmode`,
never the canonical `hw_mode`, so `option hw_mode '11ad'` alone lands on `band = '2g'`.

**ucode has no silent null-deref.** `uc_vm_insn_load_val()` raises
`EXCEPTION_REFERENCE` ("left-hand side expression is null") on property access
against null — it does not yield undefined, so an unguarded `dev_config.x` aborts
the whole radio setup. Do **not** read the `dev_config?.htmode` optional-chains in
`iface.uc` as the house style: they landed 2026-07-04/05, before `97e8911c9bda`
(below) made them unnecessary. Plain `dev_config.band` is what the current tree
writes, both in the `sae-compat` arm and at the call site in `ap.uc`.

**Release branches diverge here.** `97e8911c9bda` ("wifi-scripts: pass device
config to parse_encryption for station mode", 2026-07-10) added the missing second
argument to the `supplicant.uc` call. It is on `main` only — `openwrt-25.12` and
`openwrt-24.10` still call `iface.parse_encryption(config)` with one argument, so
`dev_config` is null there for every `sta`/`mesh`/`adhoc` interface. On 25.12 that
is not merely latent: the unguarded `dev_config.band != '6g'` in `iface.uc`'s
`case 'sae-compat':` arm throws today for any `sta`/`mesh`/`adhoc` interface using
`encryption=sae-compat`. Anything backported there that adds a `dev_config` deref
widens the breadth of that failure rather than introducing it, and the fix is to
cherry-pick `97e8911c9bda` ahead of the series. `openwrt-24.10`
has no `files-ucode/` directory at all and uses the shell path, where
`_wdev_prepare_channel()` in `netifd-wireless.sh` maps `60g) hwmode=ad` once for
all vif types — which is why the shell path never had the AP/STA asymmetry.

**A crash report is evidence about the reporter's build too.** A ucode traceback's
per-frame `file, line N` values fingerprint the installed package: walking the
file's history (`git show $rev:$path | sed -n '<N>p'`) identifies which revision
produced it. Worth doing before revising a recommendation an author says failed —
in #24586 the frames matched a `supplicant.uc` four months older than the PR base,
i.e. the one-argument call above, while the cited `iface.uc` line matched main.
When the deref is on the object rather than the property, the crash cannot
distinguish which property was proposed.

See also [[backport-check-changed-line-dependencies]].

**Outcome (#24586 merged 2026-08-18, backported by #24762).** The maintainer's fix order
held: `97e8911c9bda` first, then the three 60G commits `63d47187136e` (mac80211.uc
`bands_order`), `aac62cf2e5e0` (hostapd.uc `hw_mode = 'ad'`) and `00045786e600` (iface.uc
`dev_config.band == '60g'`). Note the merged set is **three** commits — hauke dropped
#24586's fourth, the `PKG_RELEASE` bump, so `main` is still `PKG_RELEASE:=1`
(see [[pkg-release-not-bumped-on-release-branches]]).

**The 60G chain, verified end to end on the 25.12 base.** Nothing else from `main` is
needed to make it work; each link was checked, not assumed:

- `wifi-detect.uc` writes the band key `"60G"` (freq > 50000) into `board.json`;
  `files/lib/wifi/mac80211.uc` filters `bands_order` on that exact spelling and then
  `lc()`s it, so the emitted `option band` is `60g` — which is in the `band` enum of
  `wireless.wifi-device.json`, so `validate('device', …)` accepts it.
- `freq_to_channel()` has a DMG arm (`58320..70200 → (freq-56160)/2160`), so
  `default_channel` is 1; `max_width` falls through to 20 and `htmode` resolves to
  `NOHT`. `get_channel_frequency('60g', 1)` = 58320 agrees in the other direction.
- STA side: `wpa_pairwise == 'GCMP' → pairwise = group = 'GCMP'` already exists in
  25.12's `supplicant.uc` (~:186), so `0bab595808` ("map the configured pairwise cipher
  for station mode") is *not* a prerequisite for the 60G cipher fix.

**Why only the ucode path ever had the AP/STA asymmetry, confirmed.**
`files/lib/netifd/netifd-wireless.sh` `_wdev_prepare_channel()` maps `60g) hwmode=ad` for
every vif type, and `hostapd.sh` appends `hw_mode=$hwmode` verbatim — so `hw_mode=ad` is
not a new spelling for hostapd, it is what the shell path has always emitted.

**`files/` vs `files-ucode/` decides who gets a fix.** `Package/wifi-scripts/install`
copies `files/*` unconditionally and `files-ucode/*` only when `CONFIG_WIFI_SCRIPTS_UCODE`
(which is `default y`). `files/lib/wifi/mac80211.uc` is in `files/`, with no shadow under
`files-ucode/`, so config-generation fixes there reach both paths while anything under
`usr/share/ucode/wifi/` reaches only the ucode path. Check which directory a hunk lands in
before describing its blast radius.

**ucode's null-deref, straight from the source.** `uc_vm_insn_load_val()` at
`repos/ucode/vm.c:1226` raises `EXCEPTION_REFERENCE` "left-hand side expression is null"
for anything that is not `UC_OBJECT`/`UC_ARRAY`/`UC_RESOURCE`. A missing ucode argument is
`null`, so an unpassed `dev_config` aborts the radio setup rather than yielding undefined.

**What `hw_mode` costs when it is wrong: hostapd matches it by exact equality.**
`hostapd_select_hw_mode()` (`src/ap/hw_features.c`, ~:1285) loops the phy's advertised
modes for `mode->mode == iface->conf->hw_mode` and nothing else, and nl80211 reports a DMG
band as its **own** mode — `driver_nl80211_capa.c` ~:2208,
`freq > 50000 → HOSTAPD_MODE_IEEE80211AD`, not `…_IEEE80211A`. So `hw_mode=a` on a
60 GHz-only phy leaves `current_mode == NULL` and falls through to
`"Hardware does not support configured mode (%d)"` / `return -2`, which
`hostapd_setup_interface_complete_sync()` (`src/ap/hostapd.c` ~:2244) turns into
`"Could not select hw_mode and channel. (-2)"` + `goto fail`. The AP does not come up.
The two escape hatches there need `WPA_DRIVER_FLAGS_ACS_OFFLOAD` (set only from QCA/BRCM
vendor commands) or `hw_mode == …ANY`; `wil6210` registers only the four
`QCA_NL80211_VENDOR_SUBCMD_DMG_RF_*` subcommands (139-142), so neither applies. Practical
consequence: the `bands_order` commit and the `hw_mode = 'ad'` commit are inseparable on
the ucode path — the first alone generates a 60 GHz radio that the second is what makes
startable. Also note an unknown `hw_mode` string is a *fatal* config error in
`config_file.c` (`return 1`), not a warning.

**hostapd/wpa_supplicant source claims are checkable locally — use the pinned revision.**
`PKG_SOURCE_VERSION` in `package/network/services/hostapd/Makefile` differs between `main`
and a release branch (25.12 pinned `ca266cc2`/2025-08-26 while main was on
`831364bf`/2026-08-07), and the matching tarball is usually already in the download cache:

```sh
git show upstream/openwrt-25.12:package/network/services/hostapd/Makefile |
    grep -E '^PKG_SOURCE_(VERSION|DATE)'
ls /home/hauke/openwrt/dl/hostapd-*            # e.g. hostapd-2025.08.26~ca266cc2.tar.zst
tar xf /home/hauke/openwrt/dl/hostapd-2025.08.26~ca266cc2.tar.zst -C "$SCRATCHPAD"
```

`package/network/services/hostapd/src/` in the OpenWrt tree is **not** the upstream source
— it is OpenWrt's own ubus/ucode glue, so grepping it for `config_file.c` finds nothing and
that absence is not evidence. Check `patches/` for anything OpenWrt changes in the path you
are reading (for `hw_features.c` it is only the noscan HT40 hunk near :567).
Two derivations settled this way: `hw_mode=ad` is accepted (`config_file.c` ~:3166), and
`ap.uc` emitting only `wpa_pairwise` is enough because `ap_config.c` ~:1633 does
`if ((bss->wpa & 2) && bss->rsn_pairwise == 0) bss->rsn_pairwise = bss->wpa_pairwise;`.

