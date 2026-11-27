---
name: ca-certificates-bump-verification
type: tooling
description: a ca-certificates bump is settled in ~10 s — PKG_HASH against Debian's .dsc Checksums-Sha256, `diff -rq` of the two tarballs (usually only certdata.txt/nssckbi.h/changelog), and a CKA_LABEL + CKA_TRUST_SERVER_AUTH diff to confirm the changelog's +/- list
learned: openwrt/openwrt#25325, 2026-09-26
verified: curl https://deb.debian.org/debian/pool/main/c/ca-certificates/ca-certificates_<ver>.dsc; grep -A3 Checksums-Sha256
---

`package/system/ca-certificates` uses `@DEBIAN/pool/main/c/ca-certificates`. It is a
Debian-native package, so the `.dsc` next to the tarball lists the sha256 of exactly
the `.tar.xz` that OpenWrt fetches. That is an independent source for `PKG_HASH`, and
it avoids the circular dl-cache check.

The Debian changelog lists only changes to **server-auth** trust. A diff of
`grep '^CKA_LABEL' mozilla/certdata.txt | sort -u` between the two versions therefore
also shows S/MIME-only roots, and roots with `CKT_NSS_MUST_VERIFY_TRUST`, which the
changelog leaves out. Their absence from the changelog is not a mismatch. A root can
also be "removed" while its label stays in the file: Atos TrustedRoot 2011 in 2.90 just
had its `CKA_TRUST_SERVER_AUTH` changed from `TRUSTED_DELEGATOR` to `MUST_VERIFY_TRUST`.
Check that attribute before claiming the changelog is wrong.

When `diff -rq` shows `Makefile`, `mozilla/Makefile` and `certdata2pem.py` unchanged
(true for 20260601→20260816), the OpenWrt `Build/Install` needs no adaptation. On
`main`, the recipe also carries `PROVIDES:=@ca-certs @ca-certificates-any`, which
`openwrt-24.10` does not have. That change is independent of version bumps, so a 24.10
bump backport should not include it.

See also [[package-version-bump-verification]] and
[[backport-trailer-names-merged-main-sha]].
