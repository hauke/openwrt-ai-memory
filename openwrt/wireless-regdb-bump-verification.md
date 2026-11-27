---
name: wireless-regdb-bump-verification
type: tooling
description: A wireless-regdb bump is settled in ~1 min — PKG_HASH from kernel.org's autosigner-signed sha256sums.asc, the commit list from the `master-YYYY-MM-DD` tags, a `diff -rq` showing whether db2fw.py/dbparse.py changed, patch 500 (world domain only) with -F0, and a db2fw.py rebuild that reproduces the shipped regulatory.db byte-for-byte
learned: openwrt/openwrt#25008 (wireless-regdb 2026.05.30 -> 2026.09.03), 2026-10-03
verified: curl https://cdn.kernel.org/pub/software/network/wireless-regdb/sha256sums.asc | grep 2026.09.03; git clone --bare https://git.kernel.org/pub/scm/linux/kernel/git/wens/wireless-regdb.git; git log master-2026-05-30..master-2026-09-03
---

`package/firmware/wireless-regdb` is a two-line bump (`PKG_VERSION`, `PKG_HASH`) with one
local patch and a `Build/Compile` that **regenerates** `regulatory.db` from the patched
`db.txt` with upstream's `db2fw.py` (unsigned; the shipped `.db`/`.p7s` are discarded).

**`PKG_HASH`**: `https://cdn.kernel.org/pub/software/network/wireless-regdb/sha256sums.asc`
lists every release (old and new hash in one request, and the directory listing answers
"is this the newest?"). It is clearsigned by the "Kernel.org checksum autosigner",
`632D3A06589DA6B1`, fetchable from
`git.kernel.org/pub/scm/docs/kernel/pgpkeys.git/plain/keys/632D3A06589DA6B1.asc`
(keys.openpgp.org serves it with no UID, so gpg skips it). The per-tarball `.tar.sign`
covers the *uncompressed* `.tar` and is signed by Chen-Yu Tsai (wens), subkey
`DA73759BF8619E484E5A3B47389A54219C0F2430`; get it from keyserver.ubuntu.com (not in
pgpkeys.git). Use a throw-away `GNUPGHOME` in `$SCRATCHPAD`.

**Commit list**: upstream tags each release `master-YYYY-MM-DD`; a bare clone of
`git.kernel.org/pub/scm/linux/kernel/git/wens/wireless-regdb.git` is a few seconds, and
`git log --format='%h %s' master-<old>..master-<new>` reproduces the changelog lines
authors paste. Commit-message changelog layout is not fixed across past bumps (sha+subject,
bare subjects, indented "Change-log since …") — don't flag the form.

**Build impact**: `diff -rq` the two tarballs (old one is in the dl cache). If only `db.txt`
and the generated `regulatory.{bin,db}`/`.p7s`/`sha1sum.txt` changed, `Build/Compile` is
unaffected. Running `python3 db2fw.py out.db db.txt` on the unpatched new tree reproduces the
shipped `regulatory.db` byte-for-byte (true for 2026.09.03), so a successful rebuild of the
patched tree is a faithful check. `patches/500-world-regd-5GHz.patch` touches only
`country 00` (drops NO-IR on ch 36-48), so it applies at a fixed offset unless the world
domain changes — check with `patch -p1 -F0`.

**Backports**: regdb bumps since 2025.10.07 were picked to `openwrt-25.12` and
`openwrt-24.10`, mostly the same day. Not always: 2026.09.03 (`main` 2026-10-03) went
to 25.12 the next day inside the multi-package #25589, with no 24.10 PR open at the time, and the package dir was identical on all three branches at
2026-10-03; `git merge-tree --write-tree --merge-base=HEAD^ upstream/<branch> HEAD`
confirms the pick (see [[tools-host-bump-scope-and-checks]] for why `--merge-base`).

Sibling recipes: [[linux-firmware-bump-verification]], [[package-version-bump-verification]].
