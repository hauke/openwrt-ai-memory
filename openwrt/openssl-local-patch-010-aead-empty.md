---
name: openssl-local-patch-010-aead-empty
type: subsystem
description: The two halves of openssl's local 010-fix-aes-gcm-siv-cipher.patch diverged at 3.5.8 — upstream fixed the AES-GCM-SIV empty-message case in aes_gcm_siv_finish(), not AES-SIV — and the patch's `in = &empty` substitution defeats the CVE-2026-75803 tag check on the EVP_Cipher() path
learned: openwrt/openwrt#24915 (openssl 3.5.7 -> 3.5.8), 2026-08-27; re-verified and extended by openwrt/openwrt#24944 (drop the GCM-SIV hunk), 2026-09-11; 3.5.9 status added by openwrt/openwrt#25557, 2026-10-04; 25.12 parity checked on openwrt/openwrt#25558, 2026-10-04
verified: tar xf openssl-<ver>.tar.gz && sed -n '/aes_gcm_siv_finish/,/^}/p' providers/implementations/ciphers/cipher_aes_gcm_siv_hw.c; sed -n '/static int aes_siv_cipher/,/^}/p' providers/implementations/ciphers/cipher_aes_siv_hw.c
---

`package/libs/openssl/patches/010-fix-aes-gcm-siv-cipher.patch` (Felix Fietkau,
2bc79783233c) substitutes a static empty byte for a NULL `in` in **two** provider
entry points — `ossl_aes_gcm_siv_cipher()` in `cipher_aes_gcm_siv.c` and
`siv_cipher()` in `cipher_aes_siv.c` — so that an empty Update is routed to
encrypt/decrypt instead of being read as a finalisation request. Treat the two hunks
separately from 3.5.8 onwards; they are no longer in the same state.

**AES-GCM-SIV: fixed upstream in 3.5.8, so the hunk is redundant.** Upstream fixed
the same bug from the other end, in `aes_gcm_siv_finish()`
(`cipher_aes_gcm_siv_hw.c`): when `ctx->generated_tag == 0` it now calls
`aes_gcm_siv_encrypt/decrypt(ctx, NULL, NULL, 0)` itself. Vanilla 3.5.8 passes every
empty-message AES-GCM-SIV round trip the patch was written for — empty Update+Final,
Final alone, with and without AAD.

**AES-SIV: still broken upstream.** `cipher_aes_siv.c` and `cipher_aes_siv_hw.c` were
not touched; on vanilla 3.5.8 an AES-128-SIV empty-message encrypt still fails
(`EVP_EncryptUpdate` returns 0). That half of the patch is still load-bearing.

**The GCM-SIV hunk has a cost, and it is the CVE-2026-75803 shape.** 3.5.8 fixed
"AEAD decryption with an empty ciphertext can report success without verifying the
supplied authentication tag when the operation is finalized by calling
`EVP_Cipher()`". Because the patch rewrites `in` *before* dispatch, the finalisation
becomes a zero-length decrypt and the tag is never compared — for AES-GCM-SIV only;
the AES-SIV hunk does still verify. Measured on four builds (3.5.7/3.5.8 x
vanilla/patched), forged tag + `EVP_Cipher(ctx, out, NULL, 0)`:

|                | GCM-SIV | SIV | ChaCha20-Poly1305 | OCB |
|---|---|---|---|---|
| 3.5.7 vanilla  | -1*     | -1* | **0**  | **0** |
| 3.5.7 patched  | **0**   | -1  | **0**  | **0** |
| 3.5.8 vanilla  | -1      | -1* | -1     | -1    |
| 3.5.8 patched  | **0**   | -1  | -1     | -1    |

(*rejects the genuine tag too, so not a real verification.) So it is pre-existing, not
a regression of any one bump — but from 3.5.8 the local patch is the only reason
OpenWrt's libcrypto still accepts that forgery.

**The trap that makes this easy to get backwards:** for an AEAD
(`EVP_CIPH_FLAG_CUSTOM_CIPHER`) `EVP_Cipher()` returns the *number of bytes written*,
so **0 is success** and only a negative value is a rejection —
`crypto/evp/evp_lib.c` translates the provider's `ccipher` result as `0 => -1,
1 => outlen`. A test that asks "did it return > 0" scores an accepted forgery on an
empty message as a rejection.

Exposure inside OpenWrt is nil as of 2026-08: nothing in `openwrt.git` or in the core
sibling repos calls `EVP_Cipher()` or uses AES-GCM-SIV, and hostapd implements AES-SIV
itself in `src/crypto/aes-siv.c` rather than through OpenSSL's cipher. The surface is
feed and third-party packages linking the shipped libcrypto.

## Four upstream-attribution traps, all settled (2026-09-11)

**`bdeb0cd994d9` looks like the wrong citation and is not.** Its subject is "Check the
tag on `EVP_Cipher()` finalize: Poly1305 and OCB AEADs" — no mention of GCM-SIV. But it
is the 3.5 backport of master's `5741d29a5f35`, and the backport body carries a
paragraph the master commit does not: *"AES-GCM-SIV also failed to generate a tag when
Final was its first empty-message operation…"*, ending `Fixes CVE-2026-75803`. Read the
*backport's* message, not master's.

**`609bcb24866d` is a decoy.** Subject "Fix handling of empty-ciphertext messages in
AES-GCM-SIV **and AES-SIV**" reads as the upstream AES-SIV fix that would make the kept
hunk redundant too. It is not: that is CVE-2026-45446 (all-zero tag accepted on context
reuse), it is already in **3.5.7**, and its `cipher_aes_siv.c` hunk only resets
`sctx->final_ret`. Master's `aes_siv_cipher()` still opens with
`if (in == NULL) return ossl_siv128_finish(sctx) == 0;`, so the AES-SIV half stays
load-bearing.

**3.5.7 vanilla fails *every* empty-message GCM-SIV operation**, not just the terminal
`EVP_Cipher()` one in the table above: encrypt with `in = NULL` → 0, `Final` alone → 0,
decrypt with the *genuine* tag → 0. So on any tree still at 3.5.7 the GCM-SIV hunk is
load-bearing and dropping it is a regression — the drop travels with the 3.5.8 bump or
not at all. (Historical since 2026-08-29: `openwrt-25.12` took 3.5.8 in 7ac5eaf362 and
the drop in c9e33c7467, so both branches carry the same SIV-only `010`.)

**Dropping the hunk restores one vanilla quirk the patch was masking.** With the tag set
*after* an empty Update (legal per the EVP docs, any time before Final),
`EVP_DecryptUpdate(ctx, out, &l, NULL, 0)` on AES-GCM-SIV returns **0** on vanilla 3.5.8
and **1** with the hunk; `EVP_DecryptFinal_ex()` returns 1 either way. Upstream's bug,
restored rather than introduced, and unreachable from anything in-tree.

## 3.5.9 (2026-09-29): the AES-SIV hunk is still load-bearing

3.5.9 leaves `cipher_aes_siv.c` and `aes_siv_cipher()` untouched (`in == NULL` still
means finish), so vanilla 3.5.9 still fails an empty-message AES-SIV encrypt. Its
"stale success on AES-SIV authentication failure" item is `df2ac3f12593` (backport of
`031a8ccf6496`), confined to `crypto/modes/siv128.c`: `ossl_siv128_encrypt/decrypt()`
now set `final_ret = -1` on every failure exit, not just leave it. It composes with
`010` and closes a stale success that `010` made reachable on 3.5.8: SET_TAG(genuine
empty-message tag), `DecryptUpdate(NULL,0)` (routed by `010` to an empty decrypt,
`final_ret = 0`), `DecryptUpdate(6 bytes)` (fails, `crypto_ok` spent), `DecryptFinal`
→ **1** on 3.5.8+series, **0** on 3.5.9+series. Forged-tag rejection on the
`EVP_Cipher()` path is unchanged (−1 on all four builds). Still open on every build:
`EncryptFinal` with *no* Update on an empty AES-SIV message fails, because `010` only
covers the Update path by design.

**Running upstream's own tests on a patched tree:** `./Configure no-shared no-docs
linux-x86_64 && make -j8 && make test TESTS="test_evp_extra test_evp"` (~2 min). With
the full OpenWrt series it fails `test_alternative_default` and
`test_provider_unload_effective` in `evp_extra_test2`. That is caused solely by patch
`150-openssl.cnf-add-engines-conf.patch` (`activate = 1` on the default provider in
`apps/openssl.cnf`): `patch -R` 150 and `test_evp_extra` passes in full. It is not a
library defect and not a bump regression. Run a single test with
`OPENSSL_CONF=/dev/null ./util/wrap.pl ./test/evp_extra_test -test <name>`. The SIV
cases are `test_aes_siv_ctx_reuse` and `test_aes_siv_ctx_{dec,enc}_retval`, and
`test_evp` covers `evpciph_aes_siv.txt`.

Recipe: `./Configure no-shared no-tests no-docs no-apps linux-x86_64 && make -jN
build_libs` is ~2 min per tree, three trees in parallel on 16 cores; link the test
program straight against `<tree>/libcrypto.a`. `package/libs/openssl/patches/` has no
`series` file (glob-ordered), so renaming a patch is free if the `NNN-` prefix is kept —
and 8 of its 9 patches carry the `From <hash> Mon Sep 17 00:00:00 2001` line, `010-`
being the only one without, so the bot's git-header warning is *not* a per-directory
false positive there.

**`openwrt-25.12` carries the same `010` (checked 2026-10-04 at 3.5.9).** The branch's
series is byte-identical to `main`'s except `110-openwrt_targets.patch`, where 25.12 still
carries the `linux-arc-openwrt` entry that main dropped in e3271a6786 (CORRECTED 2026-10-05:
this line used to say "riscv64"; the riscv64 entry is identical on both), so a
`main`-side `010`/SIV analysis carries over to a 25.12 backport unchanged
(`git diff upstream/main <head> -- package/libs/openssl/patches/`). The patch-150 failure
of the two `evp_extra_test2` tests reproduces on 25.12 too. The Makefiles do differ
(`main` has KTLS, `$(ATOMIC64_DEPENDS)`, `-Wl,--as-needed`), so `main`'s `PKG_RELEASE`
runs ahead: at 3.5.8 it was 3 on `main` and 2 on 25.12. As a result, `cherry-pick -x` of
an openssl version bump conflicts on the old `PKG_RELEASE` context line. That conflict is
expected, and resolving it to `1` gives a diff identical to `main`'s.

See also [[package-version-bump-verification]],
[[kernel-patch-dir-numbering-and-headers]].
