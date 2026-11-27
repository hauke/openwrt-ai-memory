---
name: quilt-refresh-hunk-header-context
type: false-positive
description: A refreshed patch whose hunk header is a bare `@@ -N,7 +N,7 @@` with no function context is not hand-edited — `make package/<p>/refresh` runs diff with `-p` and GNU diff omits the name when no candidate line precedes the hunk; regenerate with `diff -up` to settle it
learned: openwrt/openwrt#24701, 2026-08-20; 40-char annotation section #25593, 2026-10-12
verified: grep -n QUILT_DIFF_OPTS include/quilt.mk  (line 173: QUILT_DIFF_OPTS="-p" $(QUILT_CMD) refresh -p ab --no-index --no-timestamps)
---

A version bump that "refreshes patches" often changes a hunk header from
`@@ -4154,7 +4154,7 @@ extern void uITRON4_free(void *p) ;` to a bare
`@@ -4281,7 +4281,7 @@`, and the lost function context looks like someone edited the
line number by hand instead of running the refresh. It usually is not.
`include/quilt.mk:173` refreshes with `QUILT_DIFF_OPTS="-p"`, i.e. GNU `diff -p`,
which searches *backwards* for a line starting with an alphabetic character, `_` or
`$` — where the preceding lines are comments and `#if`s, as in
`wolfssl/wolfcrypt/settings.h` around line 4281, it correctly emits nothing.

Settle it by regenerating the patch, which needs no buildroot and takes under a minute:

```sh
tar xzf "$DL/<pkg>-<newver>.tar.gz" <src>/<path/to/file>       # download cache
mkdir -p a b && cp <file> a/<path> && cp <file> b/<path>
(cd b && patch -p1 -s < <in-tree patch>)                        # or patch -F0 to prove zero fuzz
diff -up --label a/<path> --label b/<path> a/<path> b/<path>
```

Byte-identical output, hunk header included, means the patch is exactly what
`make package/<pkg>/refresh` produces. `patch -p1 --dry-run -F0` separately proves the
refreshed line number is right: it reports `Hunk #1 succeeded at <N>` with no fuzz and
no offset.

**Re-offsetting a whole series (the backport case).** When a cherry-picked package fix
changes how many lines an earlier patch inserts, every later patch touching the same
file needs new offsets, and the check is the *series*, not the one patch. Replay all of
them against the branch's exact source with `patch -F0`: zero fuzz **and** no `offset`
line on any hunk means every re-offset number is right, not merely close enough for
`patch` to recover.

```sh
tar --zstd -xf "$DL/<pkg>-<PKG_VERSION>.tar.zst" -C "$SCRATCHPAD"     # git-sourced pkgs
cd "$SCRATCHPAD/<pkg>-<ver>"
for f in <openwrt>/package/<area>/<pkg>/patches/*.patch; do
    patch -p1 -F0 --no-backup-if-mismatch -i "$f" | grep -iE 'offset|fuzz|FAILED'
done
```

For `PKG_SOURCE_PROTO:=git` packages the cache file is `<PKG_NAME>-<PKG_VERSION>.tar.zst`
and its `sha256sum` is `PKG_MIRROR_HASH` — so one `sha256sum` proves you are patching
the *branch's* source and not some other revision. On #24767 (ppp 2.5.2 on 25.12 vs
2.5.3 on main) this settled the whole diff in about a minute: 16/16 patches, zero fuzz,
zero offset.

**The reverse case: a `git format-patch` annotation is too long, and that is a real failure.**
GNU `diff -p` truncates the function annotation to **40 characters**; git writes up to 80. So
a backport copied straight from `git format-patch` (`@@ -515,6 +515,15 @@ static void
sfp_quirk_ubnt_uf_instant(const struct sfp_eeprom_id *id,`) is rewritten by
`make target/linux/refresh` to `… static void sfp_quirk_ubnt_uf_instant(co`, even when every
line number is right. CI's `Check Kernel patches` then fails on **every** target of that
kernel series, 6.12 included, where nothing else had shifted (#25593, 2026-10-12). On `main`
the count is 0 of 875 patches in `backport-6.12`/`-6.18`, `pending-6.18` and `hack-6.18`, so a
single annotation longer than 40 characters is a guaranteed refresh mismatch. Checking a PR's
new patches takes one line:

```sh
grep -h '^@@ ' <new>.patch | sed -E 's/^@@ [^@]+@@ ?//' | awk 'length($0)>40'
```

The download cache usually already holds the tarball of the version under review — the
maintainer built it when merging the `main` side — so `sha256sum` on the same file also
settles `PKG_HASH` without any network. See also [[pkg-mirror-hash-reproducible]] for
the git-sourced `PKG_MIRROR_HASH` case, which is the harder one.
