---
name: hostapd-pmf-independent-of-psk-sha256
type: subsystem
description: hostapd negotiates PMF with ordinary WPA-PSK independently of advertising WPA-PSK-SHA256
learned: openwrt/openwrt#26277, 2026-11-01
---

Verified in the cached hostapd-2026.08.07~831364bf source: `src/ap/wpa_auth_ie.c`'s `wpa_own_rsn_capab()` sets MFPC whenever the PMF configuration is not NO_MGMT_FRAME_PROTECTION. In `wpa_validate_wpa_ie()`, `sm->mgmt_frame_prot` depends on AP PMF configuration (including RSNE override variants) and the station's MFPC capability. That assignment does not require WPA-PSK-SHA256 selection; ordinary WPA-PSK can negotiate PMF. This is a source-level fact, not an over-the-air interoperability test.
