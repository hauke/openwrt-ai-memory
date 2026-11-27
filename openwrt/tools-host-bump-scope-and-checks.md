---
name: tools-host-bump-scope-and-checks
description: A `tools/<lib>` CVE bump only fixes the build host — the copy that ships is usually in the openwrt/packages feed and stays vulnerable; plus the three checks a host-tool bump actually needs (real CI job — Linux only for conditional tools, the macOS job is a bare defconfig; host build with the exact HOST_CONFIGURE_ARGS; upstream Changes at the tag)
learned: openwrt/openwrt#25134 (tools/expat 2.8.2 -> 2.8.4), 2026-09-12
verified (#25329, 2026-09-26): merge-tree --merge-base=62e7565f0e^ on the 24.10 PR head rc=0 where the plain form gave rc=1; gh api repos/openwrt/packages/contents/libs/expat/Makefile showed PKG_VERSION:=2.8.2 while tools/expat moved to 2.8.4; configure+make of the 2.8.4 tarball with the Makefile's exact flags exits 0
---

**Scope first: `tools/` is the build host, not the firmware.** A `tools/<lib>: update to X`
commit whose body lists CVEs is fixing a *host* library. For expat the consumers are host
`cmake` (`--system-expat`, `tools/cmake/Makefile`) and host `gdb` (`--with-expat`,
`toolchain/gdb/Makefile`); nothing goes into an image. Remote-DoS CVSS scores in the commit
body describe network-facing parsers, which a build-host static lib is not — say so, so the
maintainer does not over-prioritise.

The corollary is the useful half: **the copy that does ship is in the `openwrt/packages`
feed and this PR does not touch it.** At the time of #25134 `tools/expat` went to 2.8.4 while
feed `libs/expat` sat at 2.8.2 with the very `PKG_HASH` the PR replaced — same CVEs, still
live, different repository. Check it in one call and mention it:

```sh
gh api repos/openwrt/packages/contents/libs/<pkg>/Makefile --jq '.content' | base64 -d \
    | grep -E 'PKG_VERSION|PKG_RELEASE|PKG_HASH'
```

Release branches lag further (25.12 was on 2.7.3, 24.10 on 2.7.1; #25328/#25329 then backported
the 2.7.x chain up to 2.7.5) — and a `main` bump usually will **not** cherry-pick onto a branch
that skipped the intermediate versions, because the hunk context carries a version the branch
never had. CORRECTED (#25329): test a *cherry-pick* with
`git merge-tree --write-tree --merge-base=<sha>^ <branch-head> <sha>`. Plain
`git merge-tree --write-tree <branch> <sha>` is a full 3-way merge of the two histories and
reports a spurious conflict (rc=1) for a pick that applies cleanly. Chain the picks by feeding
the first line of each result in as the next `<branch-head>`. When a backport stops short of
`main`'s version, check whether the remaining bumps apply on top (for #25329, 2.8.2 + 2.8.4
did) and ask why they were left out.

**What a host-tool bump still needs checked** (everything in
[[package-version-bump-verification]] applies, but most of it is vacuous here — no local
patches, no target ABI, no `PKG_RELEASE`: `tools/expat` has never had one, and only 22 of 73
`tools/*/Makefile` do):

1. `PKG_HASH` against the GitHub release asset `digest`, plus `curl -IL` on the interpolated
   `PKG_SOURCE_URL` — a `$(subst .,_,$(PKG_VERSION))` tag scheme is worth resolving by hand.
2. **Build it with the Makefile's exact `HOST_CONFIGURE_ARGS`** in the scratchpad (expat:
   ~30 s). This is not redundant with CI, because an option upstream deleted is only a
   `configure: WARNING: unrecognized options: …` line and configure still exits 0 — so also
   grep `AC_ARG_WITH`/`AC_ARG_ENABLE` in the new `configure.ac` for each flag the Makefile
   passes. Same trap as [[uboot-defconfig-verify-without-toolchain]].
3. The CVE list against upstream's own changelog **at the tag**, not at master:
   `gh api repos/<o>/<r>/contents/<path>/Changes?ref=<TAG> --jq .content | base64 -d`.
   Skipped releases count — a 2.8.2→2.8.4 bump must list 2.8.3's CVEs too.
   For a multi-format tool, also map each CVE to code the host build actually compiles.
   For #25597 (7z), nine of the ten changelog CVEs were in handlers `7zr` does not contain,
   and the one it does contain (26.02, XZ) was the one the commit left out. See
   [[tools-7z-host-build-facts]].

Unlike the kernel matrix in [[ci-builds-one-subtarget-per-target]], CI here is honest,
**for the Linux job**. A `tools/` diff triggers "Build host tools for linux and macos based
systems". Its buildbot-container job writes `CONFIG_BUILD_ALL_HOST_TOOLS=y` and runs
`make tools/install`, so every tool is compiled there, and green means built.

CORRECTED (#25500, 2026-09-30): **the macOS job is not the same.** In
`openwrt/actions-shared-workflows` `tools.yml`, `build-macos-latest` runs a bare
`make defconfig`: default target mediatek, `BUILDBOT` unset so `SDK` is unset, and no
`BUILD_ALL_HOST_TOOLS`. So it builds only `tools-y` plus the conditional tools whose gate
that defconfig happens to satisfy. The ~17 `tools-$(if $(CONFIG_BUILD_ALL_HOST_TOOLS)…)`
lines in `tools/Makefile` include b43-tools (gated on `SDK`/`kmod-b43`/`BRCMSMAC_USE_FW_FROM_WL`),
which is therefore never built on macOS, on `main` or in a PR. A green macOS check is
evidence only for an unconditional tool such as expat (`tools-y += expat`). Check the tool's
line in `tools/Makefile` before citing it. The macOS log/config artifacts need the `actions`
scope (403 here), so the Makefile gate is the evidence you can get.
