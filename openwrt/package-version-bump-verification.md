---
name: package-version-bump-verification
type: tooling
description: A package version bump is fully checkable offline — PKG_HASH against the GitHub release asset `digest` (not the local dl cache, which is circular), dropped patches proven present by applying them to the old tarball and diffing against the new one, kept patches proven still needed with a four-tree build matrix, plus config-symbol, SOVERSION and default-config sweeps
learned: openwrt/openwrt#24818 (mbedtls 3.6.6 -> 3.6.7 on 25.12), 2026-08-22
verified: gh api repos/Mbed-TLS/mbedtls/releases/tags/mbedtls-3.6.7 --jq '.assets[] | {name,size,digest}'
---

Six checks settle almost every "update to X.Y.Z" PR, and all but the last are local or
one API call. Run them in this order; the second is the one that actually matters.

**1. `PKG_HASH` — against upstream, not against the download cache.** The tarball in
`/home/hauke/openwrt/dl` may well have been fetched *using the Makefile under review*, so
hashing it proves nothing. GitHub serves the release asset's own digest:

```sh
gh api repos/<owner>/<repo>/releases/tags/<tag> --jq '.assets[] | {name,size,digest}'
```

It returns `sha256:<hex>` plus `size`; compare both against `PKG_HASH` and `ls -l` of
the cached file. (Works for any GitHub-released package, which is most of `package/libs`.)

**2. A dropped patch — prove the fix is *in* the new tarball, don't take the commit's
word.** "Remove backported upstream patches that are included in this release" is the
single highest-risk line in a version bump, and on a release branch a silently lost
local fix is the worst outcome. Extract both tarballs from the cache, apply the deleted
patches to the *old* one, and diff the touched file against the *new* one:

```sh
tar xf $DL/pkg-OLD.tar.bz2 -C $SCRATCHPAD; tar xf $DL/pkg-NEW.tar.bz2 -C $SCRATCHPAD
cd $SCRATCHPAD/pkg-OLD && for p in <deleted patches>; do
    patch -p1 -F0 -s < <(git show <base>:package/.../patches/$p); done
diff <(sed 's/[[:space:]]\+/ /g' pkg-OLD/<file>) <(sed 's/[[:space:]]\+/ /g' pkg-NEW/<file>)
```

Normalising whitespace matters: upstream's formatter re-wraps the code when it lands, so
a byte diff is noise. What survives the whitespace filter is either "identical — the fix
is in" or a real difference. The residual hunks double as confirmation that the *other*
advertised CVE fixes are present, which is a cheap independent check on the commit body.
Then replay the *surviving* patches over the new tarball with `patch -p1 -F0` — zero
fuzz, zero offset, per [[kernel-patch-apply-check-without-buildroot]].

**3. Config symbols the Makefile drives must still exist.** mbedtls' `Build/Configure`
runs `scripts/config.py set/unset` over 54 `MBEDTLS_*` symbols; other packages sed a
config header. A symbol renamed upstream either hard-fails or silently no-ops, and CI
only builds the *default* config, so the disabled-by-default ones are untested. Extract
every `CONFIG_<PKG>_*` from the Makefile and grep the new header for each.

**4. `ABI_VERSION` vs the upstream soname.** `grep -n 'SOVERSION' library/CMakeLists.txt`
in both trees. Unchanged soname + unchanged `ABI_VERSION` is the correct pairing for an
LTS point release.

Careful with the header diff here: `diff` on public headers flagged struct-member lines
in mbedtls' `chacha20.h` (`keystream_bytes_used`) and `ecp.h` (`h`), which reads like a
layout change under an unchanged soname. **Both were comment-only edits.** Read the hunk
before calling ABI break — filtering the diff to non-comment `^-` lines is what makes
this quick across a dozen headers.

**5. Default-config drift.** `diff -u <old>/include/.../<pkg>_config.h <new>/...` — a
flipped default changes behaviour and image size without appearing in the OpenWrt diff at
all. For 3.6.7 the only delta was a new, off-by-default option, so nothing changed.

**Where a release note claims a behaviour change, find the consumer or say there is
none.** 3.6.7 made PKCS#7 reject weak hashes and `MBEDTLS_PKCS7_C` is on by default, but
nothing in the tree calls `mbedtls_pkcs7_*`: the grep hits are `MBEDTLS_PADDING_PKCS7`
(cipher padding, unrelated) and hostapd's `CRYPTO_MBEDTLS_CRYPTO_PKCS7` block, which sits
inside `#if 0` with the comment "PKCS7 is not currently supported in mbedtls". Grep
`package/`, `tools/` **and** the sibling repos in `harness/repos/` before concluding.

**6. A *kept* patch can go stale too, not just a dropped one.** Check 2 asks whether a
deleted patch's fix is really in the new tarball; the mirror image is a patch the bump
keeps that upstream has meanwhile fixed itself — possibly in a different file, so
`patch -F0` applying cleanly proves nothing about it. The four-tree matrix settles it,
and separates "pre-existing" from "regression introduced by this bump":

```sh
# old vanilla | old + series | new vanilla | new + series
for t in v-old t-old v-new t-new; do (cd $t &&
  ./Configure no-shared no-tests no-docs no-apps linux-x86_64 >/dev/null &&
  make -j$(nproc) build_libs >/dev/null); done
gcc -I$t/include -o probe probe.c $t/libcrypto.a -lpthread -ldl && ./probe
```

For openssl that is about two minutes per tree on a normal host — `no-tests no-docs
no-apps` is what makes it cheap, and `build_libs` alone is enough to link a probe
against `libcrypto.a`. It applies to any package whose local patches change library
behaviour rather than the build. The concrete instance is
[[openssl-local-patch-010-aead-empty]], where half of one patch became redundant at
3.5.8 and the redundant half cancels one of that release's own CVE fixes.


**7. A build-option cleanup bundled into a bump: configure, don't read.** When a bump
also trims `CMAKE_OPTIONS`/`CMAKE_HOST_OPTIONS` ("dropped removed or default options"),
check it like this:

1. Extract both option lists with `git show <rev>:<Makefile>` and awk.
2. Configure the *new* tarball once with each list. A native `cmake -G Ninja` is enough
   when the options are pure feature toggles.
3. Diff `build.ninja` (after `sed`-ing the build-dir name), `config.h`, the generated
   version header, `.pc` and `*-config`, plus `grep '^<PREFIX>_' CMakeCache.txt`.

If the files are identical and the only cache difference is `:UNINITIALIZED` entries,
those are options upstream no longer reads, and the cleanup is a proven no-op.
For "does dropping `-DHAVE_LIBFOO=OFF` let it auto-link foo", build natively and read
`readelf -d … | grep NEEDED`, with a positive control that enables the feature. The
sandbox host has readline/history/lzma *with headers*, so the control really does
detect them. This took
about 10 s for libxml2 (#25800). Also, `include/cmake.mk`'s `Host/Configure/Default`
already passes `-DBUILD_SHARED_LIBS=OFF` (since c80792e666), so that line in a package's
`CMAKE_HOST_OPTIONS` is redundant. In 2026-10, libxml2 and pcre2 were the only packages
still repeating it. See [[libxml2-bump-checks]].

For the backport-specific half of a `[25.12] update to X.Y.Z` PR see
[[backport-trailer-names-merged-main-sha]] and
[[pkg-release-not-bumped-on-release-branches]] — note that a version bump legitimately
*resets* `PKG_RELEASE` to 1, and if both branches share the same pre-bump lineage the
reset needs no renumbering (mbedtls: 3.6.6 landed at 1, the patch commit bumped to 2 on
both branches, 3.6.7 resets to 1 on both).

For a `tools/<lib>` host bump most of the above is vacuous (no local patches, no target ABI);
what it needs instead is in [[tools-host-bump-scope-and-checks]].
