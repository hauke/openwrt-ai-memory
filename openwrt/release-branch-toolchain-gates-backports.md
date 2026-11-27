---
name: release-branch-toolchain-gates-backports
type: false-positive
description: A commit on main that a release branch lacks is not automatically a backport gap — openwrt-25.12 tops out at GCC 15.2.0 while main is on 15.3.0, so patches gated on a GCC version, and other toolchain-conditional fixes, are no-ops there; likewise glibc (25.12: 2.41, main: 2.43), so a "gcc 15" const-qualifier fix for C23 `strstr` is a no-op on 25.12
learned: openwrt/openwrt#24818, 2026-08-22; C23 mirror case on #25610, 2026-10-06
verified: git show upstream/openwrt-25.12:toolchain/gcc/Config.version | grep -A6 'config GCC_VERSION$'; git show upstream/openwrt-25.12:toolchain/glibc/common.mk | grep ^PKG_VERSION
---

Comparing a package's history across branches is the right instinct on a backport
review — `git log --oneline upstream/openwrt-NN.NN..upstream/main -- <path>` shows what
the release branch is missing — but a commit in that list is only a gap if it can
actually fire there.

Measured 2026-08-22, and the reason a whole class of them cannot:

| branch | `GCC_VERSION` choices | default |
|---|---|---|
| `openwrt-25.12` | 12.3.0 / 13.4.0 / **15.2.0** | 14.3.0 |
| `main` | 13.4.0 / 14.4.0 / **15.3.0** | 14.4.0 (checked 2026-10-08, #25711) |
| `openwrt-24.10` | 11.3.0 / 12.3.0 / **14.2.0** | 13.3.0 |

So `0745de60f4` "mbedtls: fix arm32 build errors with GCC 15.3", absent from 25.12 while
#24818 bumped mbedtls there, looked like a hole in the backport. It is not: the patch's
hunk is guarded by

```c
(defined(MBEDTLS_ARCH_IS_ARM32) && defined(MBEDTLS_COMPILER_IS_GCC) && MBEDTLS_GCC_VERSION >= 150300)
```

which 15.2.0 can never satisfy. Backporting it would add a dead patch.

Same on `openwrt-24.10` (#25327, 2026-09-26): GCC tops out at 14.2.0 there, so both the
`102` GCC-15.3 patch and 25.12's `-Wno-unterminated-string-initialization` (GCC 15 only)
are legitimately absent. The other 24.10-vs-25.12 mbedtls Makefile gap is that 24.10 never
took `5359639c2b`/`69f8f17f00` (config.py in `Build/Prepare`, not `Build/Configure`), which
already existed and is unrelated to any version bump. With that, the 25.12 3.6.7 pick
applied to 24.10 byte-identically. 24.10 cherry-picks name one source: 1 of 447 picks since
2025-06 carries two `(cherry picked from …)` lines, so picking a 25.12 commit instead of the
`main` one leaves a double trailer. That is cosmetic.

**glibc is a second gate, and a fix labelled "gcc 15" is often really a glibc 2.43 fix.**
`openwrt-25.12` ships glibc **2.41** and `main` ships **2.43** (`toolchain/glibc/common.mk`).
glibc 2.43 made `strstr`/`strchr`/`memchr`/… const-preserving under C23, which is
GCC 15's default. That turns `char *p = strstr(const_str, …)` into
`-Werror=discarded-qualifiers`, which is the error mdnsd `dbee5509` fixes. 2.41's
`string/string.h` has no `__glibc_const_generic` at all; I checked the tarball in the dl
cache. On 25.12's in-tree toolchains (glibc 2.41, musl) such a fix is therefore a
harmless no-op. It is neither a reason to skip the pick nor a regression fix
(openwrt/openwrt#25589, 2026-10-04). `strpbrk` is the same: 2.41's const overload
sits only under `__CORRECT_ISO_CPP_STRING_H_PROTO` (C++), and musl 1.2.5 declares
`char *strpbrk(const char *, const char *)`. That makes odhcp6c `10a52220aec9` a no-op on
25.12 too. Its pick (#25614) is worth taking only to keep the pin level with `main`.

**A plain C23 fix with no predicate is a real gap on 25.12.** GCC 15.2.0 is selectable
there (`GCC_USE_VERSION_15`), and GCC 15 defaults to `-std=gnu23`. So a "fix compilation
with GCC 15" commit is still needed when it only fixes `()` prototypes or K&R
declarations, with no version guard. Example: ead `0161349c1b` is absent from 25.12, and
there `ead.c` and `tinysrp/t_truerand.c` fail under C23 (openwrt/openwrt#25610,
2026-10-06). The clone's prebuilt toolchains are 13.3/14.4 only, but host gcc (16.2.1,
default gnu23) reproduces the failure: compile the branch's file with
`gcc -std=gnu23 -c <file>` and compare with `main`'s copy.

The check, before reporting any "main has commit X, this branch doesn't":

1. Read the patch/diff for a version, arch or config predicate.
2. Resolve that predicate on the release branch — `toolchain/gcc/Config.version` for GCC,
   `target/linux/*/config-*` for kernel options, `include/kernel-*.mk` for kernel version.
3. Only then decide whether it is a gap.

Also worth confirming the *file* the missing patch touches did not change in the version
bump under review (`diff -q old/library/common.h new/library/common.h` was identical for
mbedtls 3.6.6 → 3.6.7), so the risk profile is unchanged either way.

Complements [[backport-check-changed-line-dependencies]], which is the mirror image — a
backport that applies cleanly but is unsafe because its *dependency* is missing. Here the
missing commit is harmless because its *precondition* is missing. See also
[[package-version-bump-verification]].
