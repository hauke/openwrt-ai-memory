---
name: hostapd-mbedtls-backend-host-e2e
type: tooling
description: hostapd's mbedtls TLS backend (all of it inside patch 110) builds and runs end to end on the host in ~5 min — eapol_test vs hostapd's RADIUS server in an `unshare -rn` netns; plus the build traps, which OpenWrt variants carry an EAP peer, and the exact trigger of mbedtls ≥3.6.3's "verify without hostname" error; also the standalone `hostapd-radius` (patch 770 + radius.c) on all three TLS backends, with ASan/LSan
learned: openwrt/openwrt#25552, 2026-10-04; 25.12 cert trap + discriminating cases on #25611, 2026-10-06; standalone radius server + OpenSSL/wolfSSL on #25825, 2026-10-15
verified: tar --zstd -xf $DL/hostapd-2026.08.07~831364bf.tar.zst; apply patches 0*/1* only; make eapol_test + hostapd as below; base eapol_test EAP-TLS with ca_cert → -0x5d80, PR build → SUCCESS
---

**Where the code is.** OpenWrt's mbedtls backend for hostapd/wpa_supplicant is not
upstream hostap: `src/crypto/tls_mbedtls.c` and `crypto_mbedtls.c` exist only as new
files inside `patches/110-mbedtls-TLS-crypto-option-initial-port.patch` (Glenn Strauss
port, added by `6d1df35747d7`). No other patch touches `tls_mbedtls.c`, so a change
there needs no re-offsetting of later patches; check the `@@ -0,0 +1,N @@` count
by applying 110 alone and running `wc -l`. The header diffstat (`| 3313`) is never
updated, which matches what quilt refresh does. Both precedents exist: an in-place edit
of 110 (`00a1671248`) and a separate patch (`135-mbedtls-fix-owe-association`).
`openwrt-24.10` and `openwrt-25.12` both ship mbedtls 3.6.7, with the same 110 content.

**Who gets the EAP peer.** `wpa_supplicant-basic.config` has
`#CONFIG_IEEE8021X_EAPOL`, so `wpad-basic-mbedtls` (the default) has no EAP client.
The full variants and the mesh variants (`CONFIG_VARIANT:=full` for mesh) do:
`wpad-mbedtls`, `wpad-mesh-mbedtls`, `wpa-supplicant-mbedtls`,
`wpa-supplicant-mesh-mbedtls` and `eapol-test-mbedtls`. wifi-scripts never emit
`check_cert_subject` or `openssl_ciphers`; those options are reachable only through
`hostapd_bss_options` or hand-written configs. `ca_cert_usesystem` (`supplicant.uc` ~:160)
does set `ca_cert`.

**mbedtls ≥3.6.3 (also 2.28.10) "verify without hostname" error.**
`get_hostname_for_verification()` (`library/ssl_tls.c` ~:9894 in 3.6.7) fails only when
*all* of these hold: the endpoint is a client, **`ssl->conf->authmode` ==
`VERIFY_REQUIRED`** (the conf value, not `set_hs_authmode`), and `set_hostname` was never
called. `ustream-mbedtls.c` only ever uses `OPTIONAL`/`NONE`, so it is immune. The
fix `mbedtls_ssl_set_hostname(ssl, NULL)` stores a sentinel that
`get_hostname_pointer()` maps back to NULL, so there is no SNI and no CN check, the
same as pre-3.6.3. `mbedtls_ssl_session_reset()` keeps it. 3.6.2 has no such check.
OpenWrt does not set `MBEDTLS_SSL_CLI_ALLOW_WEAK_…_WITHOUT_HOSTNAME`.

**Host e2e recipe (works).**
1. `tar xjf $DL/mbedtls-3.6.7.tar.bz2; make -C library libmbedtls.a libmbedx509.a libmbedcrypto.a` (~1 min).
2. Unpack the hostapd tarball and apply only `0*`/`1*` patches. 600/601 add ubus/ucode
   includes and break a host build.
3. `wpa_supplicant/.config`: `CONFIG_TLS=mbedtls`, `IEEE8021X_EAPOL`, `EAP_TLS/TTLS/PEAP/MSCHAPV2/MD5`,
   `DRIVER_NONE`, `EAPOL_TEST`, **`CONFIG_SAE=y`** and **`CONFIG_EAP_AKA=y`**. Without
   AKA it fails to link `crypto_rsa_key_read`. Add `CFLAGS += -I<mbedtls>/include`,
   `LDFLAGS += -L<mbedtls>/library`, and delete `-Werror` from the
   `CFLAGS += -Werror -DEAPOL_TEST` line in `wpa_supplicant/Makefile`. GCC 15 warns in
   `ieee802_11_common.c`, and `-Wno-error` in `.config` does not override it.
4. `hostapd/.config`: `DRIVER_NONE`, `RADIUS_SERVER`, `EAP*`, `NO_VLAN`, plus **`CONFIG_SAE=y`**
   (otherwise `crypto_ec_point_compute_y_sqr` is undefined).
5. Use the server config `driver=none`, `interface=as`, `radius_server_auth_port=18120`,
   `eap_server=1`, the hwsim `auth_serv/{ca,server}.pem` and `server.key`, and
   `radius_clients.conf` (secret `radius`). Write your own two-line `eap_user` file
   (`"pap user" TTLS-PAP "password" [2]` / `* TTLS,TLS`): hwsim's has `PWD` and
   aborts the startup.
6. Run everything in one script under `unshare -rn` (`ip link set lo up` first):
   `eapol_test -c x.conf -a 127.0.0.1 -p 18120 -s radius -r 0 -t 10`.

**On openwrt-25.12 (hostapd `2025.08.26~ca266cc2`) the recipe works unchanged**, with one
trap (openwrt/openwrt#25611, 2026-10-06). That tarball's `tests/hwsim/auth_serv/server.pem`
and `user.pem` **expired 2026-04-25**, and there is no faketime in the sandbox. Take
`auth_serv/` from `hostapd-2026.08.07~831364bf.tar.zst` instead: same root CA, valid to
2027-04-06. 25.12's `tls_mbedtls.c` section of 110 is byte-identical to `main`'s; only the
Makefile hunks of 110 differ. These cases tell base and fix apart, and each was confirmed on #25611:
- EAP-TLS with `ca_cert` (base `-0x5d80`).
- `ca_cert` set to `ca-incorrect.pem` as a negative control (must fail with `certificate not trusted`).
- TTLS-PAP `check_cert_subject="O=w1.f"` (must fail with `err='Distinguished Name'`) against `"O=w1.fi"` (success).
- `openssl_ciphers="ECDHE-RSA-CHACHA20-POLY1305"` (base: `unrecognized cipher`) against the bogus `"ECDHE-RSA-AES256-GCM"` (fixed tree rejects it).

On a pre-fix tree every certificate-verifying case dies on `-0x5d80` before the DN check is reached,
so the base run cannot show the uninitialised `prefix` read.

For a single function (cipher-name mapping, DN matching), extracting it verbatim into a
small C file linked against the host mbedtls libraries is faster still. `openssl ciphers
'ALL:COMPLEMENTOFALL:@SECLEVEL=0'` gives the 158 OpenSSL names to sweep.

**Standalone `hostapd-radius` (patch 770 + `src/hostapd/radius.c`) on the host, any backend (#25825, ~10 min for all
three).** This is a different binary path from the integrated server above: `main()` diverts to `radius_main()` when
`argv[0]` contains "radius", so symlink the binary as `*-radius`.
1. Overlay first, then patch. Copy OpenWrt's `src/hostapd/radius.c` *and* `src/src/utils/build_features.h` into the
   tree. Patches 162 and 220 edit `build_features.h`, so applying the series without it stops at an interactive
   "File to patch" prompt. Then apply `0*`, `1*` and `770` only. 770 applies without the 6xx ubus patches.
2. libubox is not on the host. `cmake` the `repos/libubox` checkout (`-DBUILD_LUA=OFF -DBUILD_EXAMPLES=OFF`) into a
   scratch prefix; host `json-c` headers are present. In `hostapd/.config`: `CONFIG_RADIUS_SERVER=y`,
   `DRIVER_NONE`, `EAP_TLS/PEAP/TTLS/MSCHAPV2/MD5/GTC`, `NO_VLAN`, `SAE`,
   `LIBS += -L<prefix>/lib -Wl,-Bstatic -lblobmsg_json -lubox -Wl,-Bdynamic -ljson-c`.
3. wolfSSL: `$DL/wolfssl-5.9.2-stable.tar.gz` is a github archive with no `configure`, so run `./autogen.sh` first.
   Configure with OpenWrt's `CONFIGURE_ARGS` plus `--enable-wpas --enable-fortress --enable-fastmath --enable-static
   --disable-shared` (~3 min), and add `CFLAGS += -DWOLFSSL_USE_OPTIONS_H`. OpenSSL is the host's.
4. Run `hostapd-radius -l 2 -C ca.pem -c server.pem -k server.key -s clients -u users.json -p 18120 -i <id>`.
   - `clients` is `127.0.0.1/32 radius`.
   - `users.json` is `{"phase1":{"users":{"tls user":{"methods":["TLS"]}},"wildcard":[{"name":"*","methods":["TTLS","PEAP"]}]},"phase2":{"users":{"pap user":{"password":"password","methods":["TTLS-PAP"],"vlan-id":200}}}}`.
   - `vlan-id` makes the Access-Accept carry attributes 64/65/81, which exercises the `accept_attr` loops.
5. For LSan: `radius_main()` registers no SIGTERM handler, so the process dies without running the leak check. In the
   *test copy only*, add `eloop_register_signal_terminate()` → `eloop_terminate()`, then `kill -TERM` and `wait`.
   Before #25825 this showed two leaked `radius_server_copy_attr()` allocations per authentication.

Census for the bot's "missing Git header" warning in `hostapd/patches/` (2026-10-15): 27 of 91 patches have the mbox
`From <sha>` line, 59 have only `From:`/`Date:`/`Subject:`, and 5 have no header. That warning is noise there.

See also [[sandbox-netns-veth-daemon-testing]], [[wifi-scripts-ucode-config-flow]], [[hostapd-eap-server-tls-version-flags]].
