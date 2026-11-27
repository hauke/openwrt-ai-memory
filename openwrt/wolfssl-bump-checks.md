---
name: wolfssl-bump-checks
type: subsystem
description: wolfssl bumps — PKG_HASH settled by the release's own `.tar.gz.asc` over the github `archive/` tarball, soname is `PKG_ABI_VERSION` via libtool-abiver (upstream libtool bumps irrelevant), the one local patch is headerless since 2017 (bot warning noise), and which CVE-gating macros OpenWrt's default config defines (TRUST_PEER_CERT + OPENSSL_COMPATIBLE_DEFAULTS + CSR2 yes, RPK no) plus the hostapd call site that reaches the OCSP-multi path
learned: openwrt/openwrt#25440 (5.9.2 -> 5.9.4), 2026-10-08; 25.12 backport #25711, 2026-10-08
verified: gpg --verify wolfssl-5.9.4-stable.tar.gz.asc <github archive tarball> (Good, fpr A2A4 8E7B CB96 C5BE CB98 7314 EBC8 0E41 5CA2 9677); grep -A4 'define set_libtool_abiver' include/autotools.mk; host ./configure with the Makefile's default args, then grep wolfssl/options.h; git diff upstream/openwrt-25.12 upstream/main -- package/libs/wolfssl
---

**`PKG_HASH`.** `PKG_SOURCE_URL` is `github.com/wolfSSL/wolfssl/archive/v<ver>-stable`, and the GitHub
release carries `wolfssl-<ver>-stable.tar.gz.asc`, a detached signature over **that archive tarball**,
not over a separate upload. It has no binary asset, so the release `digest` trick from
[[package-version-bump-verification]] gives you nothing. Instead:
`curl -sSLO https://github.com/wolfSSL/wolfssl/releases/download/v<ver>-stable/wolfssl-<ver>-stable.tar.gz.asc`,
fetch key `A2A48E7BCB96C5BECB987314EBC80E415CA29677` from keys.openpgp.org (it is "wolfSSL <secure@wolfssl.com>"),
then `gpg --verify` against the downloaded archive. The same key signed 5.9.2 and 5.9.4.

**ABI.** `PKG_FIXUP:=libtool libtool-abiver` makes `set_libtool_abiver` rewrite the soname to
`libwolfssl.so.$(PKG_ABI_VERSION)`. `PKG_ABI_VERSION` is `$(PKG_VERSION).<hash of the first PKG_CONFIG_DEPENDS block>`,
so every version bump changes the ABI and rebuilds dependents by itself. Upstream's
`WOLFSSL_LIBRARY_VERSION_FIRST` moving (45 -> 46 at 5.9.4) needs no OpenWrt edit.

**The local patch.** The only one is `100-disable-hardening-check.patch`, which turns the
harden warning `#if` in `wolfssl/wolfcrypt/settings.h` into `#if 0`. It has had no git header since it
was added in 8334a23679 (2017), and 32 of 53 `package/libs/*/patches` on `main` have none either. So the
bot's "missing Git header" warning on a hunk-offset refresh is noise; #24700 carried it and was merged.
A `diff -up` regen over the patched new tree settles that the refresh is byte-exact.

**CVE applicability: OpenWrt's default config.** Run a host `autoreconf -fi && ./configure` with the
Makefile's `CONFIGURE_ARGS` at their `Config.in` defaults, then grep `wolfssl/options.h`:
- `OPENSSL_COMPATIBLE_DEFAULTS` and `WOLFSSL_TRUST_PEER_CERT` are **defined**. The unconditional
  `--enable-stunnel` sets the first, and configure adds TRUST_PEER_CERT whenever the first is present.
  wolfSSL advisories gated on "nginx/haproxy/stunnel/wpas autoconf builds" therefore apply.
- `HAVE_CERTIFICATE_STATUS_REQUEST_V2` is **defined**: `WOLFSSL_HAS_OCSP` defaults to y and adds
  `--enable-ocspstapling2`. hostapd's `src/crypto/tls_wolfssl.c` calls
  `wolfSSL_UseOCSPStaplingV2(ssl, WOLFSSL_CSR2_OCSP_MULTI, 0)` when a network sets `ocsp=`. That was
  CVE-2026-89102's exact trigger. OpenWrt's wifi-scripts never emit `ocsp`, so only hand-written
  supplicant configs and eapol_test reach it.
- `HAVE_RPK`: **not** defined (`RPK: no`). `HAVE_OCSP` and `HAVE_CRL` are both on. `USE_FAST_MATH`
  (via wpas) means the SP-math asm changes in release notes do not touch this build.

**Consumers to check against behaviour-change notes.** ustream-ssl (`ustream-openssl.c`, compiled
with `HAVE_WOLFSSL`) ignores `SSL_shutdown()`'s return value and calls `ERR_clear_error()` before
every connect/read/write. hostapd's `tls_connection_shutdown()` also ignores it. hostapd's wolfSSL
backend has no counterpart to `tls_openssl.c`'s `SSL_OP_LEGACY_SERVER_CONNECT` for
`allow_unsafe_renegotiation`. Since 5.9.4 a wolfSSL TLS 1.2 client requires RFC 5746 by default,
which OpenSSL 3 already does.

**CI coverage.** Core-packages CI (`CONFIG_ALL=y`, x86/64 + malta/be) builds every wolfssl consumer variant
and the x86_64 `--enable-intelasm` cpu-crypto build, but never `--enable-armasm` (aarch64) or
`--enable-riscv-asm`. The aarch64 gap closes in ~10 s with the clone's `aarch64_cortex-a53`
toolchain (`-mcpu=cortex-a53+crypto -flto=auto`, the Makefile's args + `--enable-armasm`), and
`testwolfcrypt` runs under [[aarch64-userspace-qemu-system-test-harness]]: 67/67 on 5.9.4.

**The RFC 5746 change really is compiled in.** A host configure with the default args gives
`HAVE_SERVER_RENEGOTIATION_INFO` defined and the summary line `Legacy Server Connect: no`. In 5.9.2
`scr_check_enabled` existed only under `WOLFSSL_HARDEN_TLS`, and `--enable-harden-tls` defaults to off.
So for OpenWrt the client-side abort is new at 5.9.4: the default is set at `src/internal.c:2808` and the
check is at `:35557`. The same configure leaves `HAVE_SECURE_RENEGOTIATION` **undefined** (`Secure
Renegotiation: no`; only `--enable-haproxy`/`--enable-apachehttpd` force it) and defines
`NO_SESSION_CACHE_REF` (set by both the `ENABLED_WPAS` block and the `FOUND_OPENSSL_COMPATIBLE_DEFAULTS` block in `configure.ac`). The 5.9.4 session-cache-reference
advisory therefore does not reach OpenWrt's build. ustream-ssl's `HAVE_WOLFSSL` server branch passes
`SSL_AD_NO_RENEGOTIATION` (alert code 100 = option bits 0x64, three no-op compat flags) to
`SSL_CTX_set_options` instead of `SSL_OP_NO_RENEGOTIATION` (0x400, which wolfSSL's compat header has
defined since at least 5.9.2). That is a real bug at pin 99f1c0db, but it is harmless while secure
renegotiation is not compiled in.

**Backports to `openwrt-25.12`.** The 25.12 Makefile lacks two `main` commits: the `https` URL
(f92ee7a8e5) and the riscv64 cpu-crypto variant (923b69ad16). A bump picks cleanly around them, and
`git diff upstream/openwrt-25.12 upstream/main -- package/libs/wolfssl` should show only those three
hunks afterwards. ustream-ssl, px5g-wolfssl and uencrypt are the same on both branches. hostapd is
pinned differently (25.12 `ca266cc24d`, main `831364bf02`, both tarballs in the dl cache). Its only
wolfSSL-including sources are `tls_wolfssl.c`, `crypto_wolfssl.c` and `fips_prf_wolfssl.c`, and
between those pins they differ by hostap `e19aa2d0a1` (NULL `in_data` guard in the receive callback)
and `c16d20f9d5` (drop an RC2 case label). Neither changes wolfSSL API use, so `main`'s consumer
analysis transfers. To read hostap history, run `git init --bare` in the scratch dir, then
`git fetch https://w1.fi/hostap.git main:refs/heads/main`. That works; the server ignores `--filter`.

Stripped aarch64 regular-variant `libwolfssl.so` size: 5.9.2 1,382,160 bytes, 5.9.4 1,447,792 bytes.

**24.10 consumer distinction (verified for #26220, 2026-10-27).** 24.10 pins
ustream-ssl `99bd3d2b` and hostapd `5ace39b0`, so 25.12's consumer analysis cannot
be transferred wholesale: `tls_wolfssl.c` differs substantially between the
2024-09-15 and 2025-08-26 source archives. The shutdown-return check does transfer:
`git show 99bd3d2b:ustream-openssl.c` ignores `SSL_shutdown()`'s return and clears
the error queue before connect/read/write; the 2024 hostapd backend likewise
ignores `wolfSSL_shutdown()`'s return. The wolfSSL package's default feature
selections configure and build on the host at 5.9.4, and `testwolfcrypt` exits 0;
this is not an OpenWrt cross/LTO or EAP interoperability test.
