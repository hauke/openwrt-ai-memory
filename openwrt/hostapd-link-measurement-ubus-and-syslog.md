---
name: hostapd-link-measurement-ubus-and-syslog
type: subsystem
description: hostapd has two independent link-measurement request paths: the ctrl-iface one sets `link_mesr_req_active`, the ubus `link_measurement_req` one (used by usteer every 30 s) does not. Since 18a969c475 both report handlers run, so each ubus-initiated report logs "Unexpected Link measurement report" — and a `wpa_printf(MSG_INFO)` in OpenWrt reaches syslog as LOG_NOTICE
learned: openwrt/openwrt#25611, 2026-10-06
verified: git show upstream/openwrt-25.12:package/network/services/hostapd/src/src/ap/ubus.c | grep -n -A45 '^hostapd_rrm_lm_req'; grep -n 'link_mesr_req_active' <hostapd src>/src/ap/rrm.c; grep -n 'link_measurement_interval' repos/usteer/main.c
---

**Two request paths, one report dispatcher.**
- `hostapd_send_link_measurement_req()` in upstream `src/ap/rrm.c` (ctrl-iface `REQ_LINK_MEASUREMENT`) sets `hapd->link_mesr_req_active` and arms `hostapd_link_mesr_rep_timeout_handler`.
- OpenWrt's ubus method `link_measurement_req` (`hostapd_rrm_lm_req()` in `src/src/ap/ubus.c`) builds its own action frame with dialog token 1 and sends it with `hostapd_drv_send_action()`. It never touches that flag.
- `WLAN_RRM_LINK_MEASUREMENT_REPORT` is dispatched in `hostapd_handle_radio_measurement()`. `600-ubus_support.patch` used to *replace* upstream's handler there with `hostapd_ubus_handle_link_measurement()`. Since `18a969c475` (main, 2026-09-24; picked to 25.12 by #25611) it calls both.
- Apart from that handler, the flag is cleared only by the timeout handler, by RRM teardown and by the next request's cancel path. So before the fix every ctrl-iface request ended in a timeout.

**Side effect of calling both.** A report answering a ubus-initiated request reaches upstream's
`hostapd_handle_link_mesr_report()` while `!link_mesr_req_active`, which logs
`Unexpected Link measurement report, token 1` at `MSG_INFO` and returns. usteer
(`usteer_ubus_trigger_link_measurement()`) calls the ubus method for each STA with the RRM link-measurement
capability every `link_measurement_interval` (default 30000 ms, `usteer/main.c`). That gives one log line per
capable STA every 30 s. Cosmetic only: the ubus `link-measurement-report` notification is still sent.

**Why an `MSG_INFO` line lands in syslog.** All of these hold in OpenWrt:
- `wpad.init` starts `hostapd -s`.
- Every `files/hostapd-*.config` and `wpa_supplicant-*.config` has `CONFIG_DEBUG_SYSLOG=y`.
- `WPA_MSG_MIN_PRIORITY` defaults to 3 (info), applied through `410-limit_debug_messages.patch`.
- `wpa_debug_level` defaults to `MSG_INFO`.
- `syslog_priority()` maps `MSG_INFO` to `LOG_NOTICE` and `MSG_DEBUG` to `LOG_DEBUG`.

So a new `MSG_INFO`+ `wpa_printf` on a hot path is user-visible log noise, while `MSG_DEBUG` is filtered
out at build time.

See also [[wifi-scripts-ucode-config-flow]].
