---
name: pkg-mirror-hash-reproducible
type: tooling
description: PKG_MIRROR_HASH is checkable by running OpenWrt's own `make package/<pkg>/download DL_DIR=<scratch>`; a hand-rolled repack must use OpenWrt's patched host tar, or repos with >100-char paths reproduce a wrong hash
learned: openwrt/openwrt#24773, 2026-08-19; corrected openwrt/openwrt#24677, 2026-08-29; package-Makefile invocation without a worktree staging_dir openwrt/openwrt#25748, 2026-10-14
verified: make package/rtl8192su-firmware/download DL_DIR=/tmp/harness/dl2 reproduced the declared dca07ce9... in 7 s; the same payload repacked with system tar 1.35 gave 7f448621..., with staging_dir/host/bin/tar it gave dca07ce9...
---

**Do this first: run the real thing.** In a prepared checkout,

```sh
make package/<pkg>/download DL_DIR=/tmp/harness/dl2 V=s
sha256sum /tmp/harness/dl2/*.tar.zst
```

takes seconds, exercises the exact method the tree would use, and needs no
reasoning about which method that is. For an unmerged package all three OpenWrt
source mirrors 404, so the fetch-and-repack path is genuinely exercised rather
than short-circuited by `download.pl`. A `Hash mismatch for file ...` line and a
non-zero exit is the finding; a silent exit 0 with the declared hash on the file
means the value is right.

**When the worktree has no `staging_dir` (the usual harness case)**, the top-level
`make package/<pkg>/download` in a `git archive` copy fails. Prereq dies on
`Prerequisite check failed`, and after `touch staging_dir/host/.prereq-build` the target
prereq dies on the clone's read-only `stamp/.target_prereq`. Call the package Makefile
directly instead. On #25748 (2026-10-14) this reproduced f2fs-tools' git-sourced hash in
about 1 s:

```sh
C=<clone>; T=$SCRATCHPAD/tree; mkdir -p $T $SCRATCHPAD/dl2 $SCRATCHPAD/tmpdl
git -C <worktree> archive HEAD | tar -x -C $T
mkdir -p $T/staging_dir/host && ln -s $C/staging_dir/host/bin $T/staging_dir/host/   # mkhash
PATH=$C/staging_dir/host/bin:$PATH make -C $T/package/<area>/<pkg> TOPDIR=$T download \
    DL_DIR=$SCRATCHPAD/dl2 TMP_DIR=$SCRATCHPAD/tmpdl V=s
```

`TMP_DIR` must already exist, because the recipe `flock`s a file inside it.
`PATH` puts OpenWrt's patched `tar` first, which covers the first trap below.

Two traps that make a hand-rolled reproduction lie:

- **`$(TAR)` is `tar` from `PATH`, and in a make run that is OpenWrt's own
  `staging_dir/host/bin/tar`**, which carries `tools/tar/patches/100-symlink-force-root-name.patch`.
  For any repo with a path longer than 100 characters GNU tar emits `@LongLink`
  pseudo-headers, and OpenWrt's tar writes `uname`/`gname` = `root` in them
  where a stock GNU tar 1.35 writes empty — different bytes, different sha256,
  same tar version. This is why CI compiles `tools/tar` before `package/download`.
  A repo with no long paths (mt76) reproduces either way, which is exactly how
  the trap stays hidden.
- **The method depends on the URL, not just `PKG_SOURCE_PROTO`.** `dl_method_git`
  in `include/download.mk` maps `https://github.com/...` + proto `git` to
  **`github_archive`** (`scripts/dl_github_archive.py`, codeload tarball
  repacked) and everything else to `rawgit` (`git archive` + repack). Run the
  script directly to check a github package:
  `TMP_DIR=<scratch> scripts/dl_github_archive.py --dl-dir=... --url=... --version=... --subdir=... --source=... --hash=...`
  — it prints `Wrong hash ..., expecting X, got Y`. Its codeload fetch fails
  intermittently (unauthenticated GitHub API is 60 req/h for the commit
  timestamp); a failure there is not evidence about the hash.

If you must repack by hand, the rawgit recipe is:

```sh
SUB="<PKG_NAME>-$(echo <PKG_SOURCE_DATE> | tr - .)~<first 8 of SOURCE_VERSION>"
git clone -q <repo> "$SUB" && (cd "$SUB" && git checkout -q <PKG_SOURCE_VERSION>)
TAR_TIMESTAMP=$(cd "$SUB" && git log -1 --no-show-signature --format='@%ct')
(cd "$SUB" && git config core.abbrev 8 && git archive --format=tar HEAD --output=../"$SUB".tar.git)
tar --numeric-owner --owner=0 --group=0 --ignore-failed-read -C "$SUB" -f "$SUB".tar.git -r .git .gitmodules 2>/dev/null
rm -rf "$SUB" && mkdir "$SUB" && tar -C "$SUB" -xf "$SUB".tar.git
(cd "$SUB" && git submodule update --init --recursive; rm -rf .git .gitmodules)
<checkout>/staging_dir/host/bin/tar --numeric-owner --owner=0 --group=0 --mode=a-s \
    --sort=name --mtime="$TAR_TIMESTAMP" -c "$SUB" | zstd -T0 --ultra -20 -c | sha256sum
```

For a `$(PROJECT_GIT)/project/<repo>.git` package, the `<repo>` argument can be the
read-only sibling checkout `harness/repos/<repo>` (`git clone` from it needs no network;
umdns → `mdnsd`). It reproduced uhttpd `702b8df1…` and umdns `726e7874…` plus both
old-pin controls on openwrt/openwrt#25589 (2026-10-04).

`TAR_TIMESTAMP` is the **committer** date (`%ct`), which is also what
`PKG_SOURCE_DATE` should say. Use the committer's *own* timezone (`git log -1 --format=%cs`),
not UTC. Of 716 `PROJECT_GIT` bumps on `main`, 39 have a local date that differs from the
UTC date, and 33 of those 39 use the local one (measured on #25587, 2026-10-04). The date
reaches the hash only through `SUB`, never through `TAR_TIMESTAMP`. `git config core.abbrev 8` matters in repos with a
`.gitattributes`; `SUB` must equal `PKG_SOURCE_SUBDIR` exactly. Always reproduce
a known-good hash first as a control — and pick a control repo with long paths,
or the control passes while the real check is wrong.

See also [[firmware-utils-bump-conventions]], [[package-version-bump-verification]].
