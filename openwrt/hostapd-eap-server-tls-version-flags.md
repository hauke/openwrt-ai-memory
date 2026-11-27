---
name: hostapd-eap-server-tls-version-flags
type: subsystem
description: hostapd's EAP-server TLS version limits (e.g. TLS_CONN_DISABLE_TLSv1_3) reach OpenSSL/wolfSSL only via eap_config.tls_flags per connection and mbedTLS only via tls_global_set_params() params.flags; tls_config.tls_flags in tls_init() limits no backend; mbedTLS cannot derive EAP keys over TLS 1.3, so on main both the integrated and the standalone RADIUS server fail TLS-1.3 peers when built with mbedTLS
learned: openwrt/openwrt#25825, 2026-10-15
verified: host builds of hostapd 2026.08.07~831364bf (0*/1*/770 + radius.c) against OpenSSL 3, mbedTLS 3.6.7, wolfSSL 5.9.2; eapol_test with phase1="tls_disable_tlsv1_3=0"; grep -n tls_flags src/crypto/tls_*.c src/eap_server/eap_server_tls_common.c src/ap/authsrv.c
---

hostapd has **three** places where TLS flags enter, and the TLS *version* bits take effect in a different one per
backend:

| entry point | OpenSSL | wolfSSL | mbedTLS (patch 110) |
|---|---|---|---|
| `tls_config.tls_flags` → `tls_init()` | ignored | only to `handle_ciphersuites()`, where `DISABLE_TLSv1_3` merely picks among SuiteB lists, so no version effect | ignored |
| `tls_connection_params.flags` → `tls_global_set_params()` | only `DISABLE_SESSION_TICKET` | same `handle_ciphersuites()`, so no version effect | **applied**: `tls_mbedtls_set_params()` → `tls_mbedtls_set_allowed_tls_vers()` |
| `eap_config.tls_flags` → `tls_connection_set_verify()` per connection (`eap_server_tls_ssl_init()`) | **applied**: `tls_set_conn_flags()` sets *or clears* `SSL_OP_NO_TLSv1_3` | **applied**: sets `NO_TLSv1_3` only if the flag is present | ignored: ORed into `tls_conf->flags`, "TODO: reprocess flags" |

So limiting the version on every backend needs **both** `params.flags` and `eap->tls_flags`. Each was tested alone and
together: `eap->tls_flags` alone leaves mbedTLS at TLS 1.3, and `params.flags` alone leaves OpenSSL/wolfSSL at TLS 1.3.
Upstream `src/ap/authsrv.c` sets `conf.tls_flags` (~:414) and `cfg->tls_flags` (~:316) but never `params.flags`.
OpenWrt's standalone server `src/hostapd/radius.c` set only `conf.tls_flags` until #25825.

**mbedTLS has no TLS 1.3 EAP key export.** `tls_connection_export_key()` in patch 110's `tls_mbedtls.c` runs
`mbedtls_ssl_tls_prf()` on the exported TLS 1.2 master secret, and `conn->tls_prf_type` is unset under TLS 1.3. Every
TLS 1.3 EAP session therefore ends in `EAP-TLS: Failed to derive key`, followed by an Access-Accept with no MS-MPPE
keys (eapol_test shows `PMK from AS` all zeros and `MPPE keys … mismatch: 1`). OpenWrt's mbedTLS builds
`MBEDTLS_SSL_PROTO_TLS1_3` by default (`package/libs/mbedtls/Config.in`). On `main` this hits:
- the integrated server (`eap_server=1`), where the default `bss->tls_flags = TLS_CONN_DISABLE_TLSv1_3`
  (`ap_config.c:149`) never reaches mbedTLS;
- the standalone `hostapd-radius` before #25825.

It only shows with a peer that *offers* TLS 1.3. wpa_supplicant disables TLS 1.3 by default for TTLS/PEAP/FAST, and
for EAP-TLS unless built with `CONFIG_EAP_TLSV1_3` (`eap_tls_common.c` ~:187-203). A default eapol_test therefore
passes, and a test must set `phase1="tls_disable_tlsv1_3=0"`.

**Reading the negotiated version from eapol_test.** The first `SSL: Using TLS version TLSv1.3` line is printed at
ClientHello time, before negotiation. Use the handshake states instead:
`SSL_connect:TLSv1.3 read encrypted extensions` means 1.3, and `read server key exchange` / `read server done` means 1.2.

See also [[hostapd-mbedtls-backend-host-e2e]], [[wolfssl-bump-checks]].
