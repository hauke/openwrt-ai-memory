---
name: uhttpd-bump-checks
type: subsystem
description: A uhttpd bump is checked offline from the sibling `repos/uhttpd` checkout. Look at upstream commits past the new pin, check new API use against the release branch's own libubox/ucode pins, and read GHSA state with `gh api` (403 = unpublished). At 373145f the realm fix 3aa7e1c still skips auth on the `-E`/error_page path. Also covers a ~1 min host runtime harness with the lua plugin, the PKG_RELEASE reset convention (6/7) and the GHSA `Link:` precedent. Lua/ucode CGI children `exit(0)`; the default config has no `httpauth`.
learned: openwrt/openwrt#25589, 2026-10-04; extended openwrt/openwrt#25613, 2026-10-06; error-page gap re-verified + 25.12 PKG_RELEASE on #25654, 2026-10-07
verified: git -C harness/repos/uhttpd log --oneline <PKG_SOURCE_VERSION>..HEAD; gh api repos/openwrt/uhttpd/security-advisories/<GHSA> --jq .state; sed -n '892,899p' harness/repos/uhttpd/file.c
---

`package/network/services/uhttpd` tracks `git.openwrt.org/project/uhttpd.git` HEAD.
`openwrt-25.12` takes each `main` bump as a verbatim pick. Its package dir equals
`main`'s state just before `c6c02f7e79` (the hexdump -v fix, PKG_RELEASE 1→2, 2026-10-05,
main only).
`main`'s `26410f4160` (→ `373145f`) reset PKG_RELEASE 2→1 after that fix. 25.12 was
already at 1, so its pick (#25654) correctly carries no PKG_RELEASE hunk. A
`git merge-file -p ours base theirs` of the three Makefiles merges cleanly to exactly that
diff. On such a pick, a missing PKG_RELEASE line is not a dropped change.

**Look past the new pin.** Run `git -C <harness>/repos/uhttpd log <new-pin>..HEAD`,
and compare with `gh api repos/openwrt/uhttpd/commits` because the local checkout can
lag. Upstream HEAD on 2026-10-06 was `373145f` (2026-08-24, merge). Since `60f64bec` it
adds `3aa7e1c` (realm fix, GHSA-5cgm-8h9x-v28c) and `82b4c79` (TCP_NODELAY).
`git diff 3aa7e1c 373145f` is byte-identical to `82b4c79`, so the merge carries nothing
of its own. The rawgit recipe reproduces `PKG_MIRROR_HASH` `3d153328…` for
`uhttpd-2026.08.24~373145f7`.

**Advisory state.** `gh api repos/openwrt/uhttpd/security-advisories/<id> --jq .state`
returns `published` with severity and CVE. An unpublished draft returns HTTP 403
("security advisories scope"), not 404. A second check needs no token: an
unauthenticated `curl -w '%{http_code}'` of the advisory URL gives 200 when published
and 404 when it is a draft. GHSA-5cgm was still a draft on 2026-10-06. Bump commits
carry `Link: …/security/advisories/GHSA-…` even before publication: `ecbb5f6e9f`
linked three GHSAs 13 days before they were published.

**PKG_RELEASE.** A source bump resets `PKG_RELEASE` to 1. Since 2020, 6 of the 7 bumps
made from a release above 1 did this (`efb4200ba5` is the exception). Check whether
`main` raised it under an open bump PR. `git merge-tree` stays clean in that case,
because the two edits touch different lines.

**Build safety on a release branch.** 25.12 pins older `libubox`, `ubus` and `ucode`
than `main`. `ustream-ssl` is the same `99f1c0db` on both branches, and it has
`ustream_ssl.server_name`, which the `-Q` SNI redirect needs. To check a bump,
grep the `+` lines of `git diff <old>..<new>` for external calls and confirm each one
in the 25.12 pin's headers (`git -C repos/libubox show <pin>:ustream.h`).
24.10 is still on `7e64e8ba` plus a `patches/0001-0017` series (`f68fa73287`).
`3aa7e1c` applies on top of that series with `patch -F0`, at offsets of about 40 lines.

**Host runtime harness (about 1 min, verified 2026-10-06).** Steps:
- Build libubox from `repos/libubox` with cmake, `-DBUILD_LUA=OFF -DBUILD_EXAMPLES=OFF`,
  installing into a scratch prefix.
  Point uhttpd's cmake at that prefix with `-DCMAKE_PREFIX_PATH=$P
  -DCMAKE_C_FLAGS=-I$P/include -DCMAKE_EXE_LINKER_FLAGS=-L$P/lib
  -DCMAKE_SHARED_LINKER_FLAGS=-L$P/lib`, and put `$P/lib` on `LD_LIBRARY_PATH` too
  (worked 2026-10-07, old and new pin built side by side).
- Copy `repos/ustream-ssl/ustream-ssl.h` into `<prefix>/include/libubox/`.
- Build uhttpd with `-DTLS_SUPPORT=ON -DUBUS_SUPPORT=OFF -DUCODE_SUPPORT=OFF
  -DLUA_SUPPORT=ON`, using the host `lua5.1`. `TLS_SUPPORT=OFF` does not compile since
  `60f64be`: `client.c` uses `cl->ssl` outside `HAVE_TLS`. OpenWrt builds with ON, so this
  does not affect it.
- `uhttpd_lua.so` is opened with a bare `dlopen()`, so put the build dir on
  `LD_LIBRARY_PATH`.
- Run `uhttpd -f -p 127.0.0.1:<port> -h <docroot> -c <conf> -l /lua -L handler.lua`, with a
  `-c` line `/lua:admin:pass` (plaintext is accepted). Probe with `curl -u`.

**Runtime facts that settle common suspicions**
- The Lua and ucode handlers run in a child created by `uh_create_process()`
  (`proc.c`). Both the child and `ucode_main()` end in `exit(0)`, so the
  `setvbuf(stdout, _IOFBF, 8192)` added in `c54ba11` loses no output. It only
  delays streaming until `uhttpd.flush()` or 8 KiB. As of 2026-10-04 nothing in the
  `openwrt` org calls `uhttpd.flush` (GitHub code search).
- `uh_handle_request()` dispatches `check_url` handlers (lua, ucode, ubus) before
  `__handle_file_request()`. Until `3aa7e1c` a realm over those prefixes was ignored. The
  harness above showed 200 on the old pin and 401 on the new one. CGI was never affected,
  because it is a `check_path` handler. Since `3aa7e1c`, lua/ucode handlers also get
  `REMOTE_USER` (it used to be nil).
- **Still open at `373145f`: the error-handler path.**
  `__handle_file_request(cl, error_handler, true)` (file.c:892-899) dispatches a
  `check_url` handler with no `uh_auth_check()`. It is reached from both the 404 path and
  the 403 path in `uh_file_request()`. In the harness with `-E /lua`, an unauthenticated
  404 or 403 request returned the realm-protected handler's output (200). A static or CGI
  error page under a realm still gets 401. `-E` is uci `error_page`. Re-verified
  2026-10-07 (#25654): with `-E /lua/err`, `GET /nonexistent` and `GET` of a mode-600
  file both returned 200 with the protected handler's output, on `60f64bec` and on
  `373145f`, while `GET /lua/x` gave 401 on `373145f`. `373145f` was still upstream
  HEAD then. At the next bump, check whether upstream closed this.
- The shipped `files/uhttpd.config` has no `httpauth` section, and its
  `option config` is commented out. Realm bypasses therefore hit only user-configured
  setups.
- New CLI flags such as `-Q` (SNI redirect) are not wired into `files/uhttpd.init`.
  They do nothing unless the user adds them.

Hash and date checks: [[pkg-mirror-hash-reproducible]]. Sibling recipes:
[[package-version-bump-verification]], [[wireless-regdb-bump-verification]].
