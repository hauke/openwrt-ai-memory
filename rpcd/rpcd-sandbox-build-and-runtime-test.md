---
name: rpcd-sandbox-build-and-runtime-test
type: tooling
description: How to build rpcd plus libubox/ubus/uci and busybox ash in the sandbox, run ubusd+rpcd as uid 1000, and drive OpenWrt shell scripts against it
learned: openwrt/rpcd#43, 2026-10-03
---

The host has gcc, cmake and json-c, but no libubox/ubus/uci headers. Build them
from the sibling checkouts into `$SCRATCHPAD/prefix` with:

    cmake -DCMAKE_INSTALL_PREFIX=$P -DBUILD_LUA=OFF -DBUILD_EXAMPLES=OFF

Gotchas, in the order you hit them:
- **uci**: copy the source to scratch first. Its CMake `configure_file`s into the
  source tree, and the sibling checkout is read-only. libuci installs into
  `$P/lib64`, not `$P/lib`.
- **rpcd**: point cmake at the prefix:

      -DCMAKE_PREFIX_PATH=$P -DCMAKE_INCLUDE_PATH=$P/include
      -DCMAKE_LIBRARY_PATH="$P/lib;$P/lib64"
      -DIWINFO_SUPPORT=OFF -DUCODE_SUPPORT=OFF

  The project's own `-Werror` stays on, so a clean build is a real compile check.
- **ubusd as non-root**: ACL files must be owned by root, which you cannot
  create. Use a scratch copy of ubusd with the
  `if (!cl || !cl->uid || !obj)` check in `ubusd_acl.c` replaced by `if (1)`.
- **Hard-coded paths**: in a scratch copy of rpcd, change
  `RPC_UCI_DIR_PREFIX` / `RPC_UCI_DIR` (`include/rpcd/uci.h`) and
  `RPC_SESSION_DIRECTORY` (`include/rpcd/session.h`) to point into scratch.
  Then add `uci_set_confdir()` after each `uci_alloc_context()` in `uci.c` and
  `session.c`. Set `-DCMAKE_INSTALL_PREFIX` so the ACL dir becomes
  `$PREFIX/share/rpcd/acl.d`.
- **Running**: start ubusd and rpcd with `-s <sock>`, using an absolute path
  for rpcd so that `exec_self()` finds it on SIGHUP. Use `session login` with a
  crypt hash from `openssl passwd -1`. `kill -HUP` exercises freeze, re-exec and
  thaw in place (the pid stays the same).
- **Reading results**: the ubus CLI prints `UBUS_STATUS_NO_DATA` as
  "No response" and `NOT_FOUND` as "Not found".

Testing an OpenWrt shell script against this rpcd:
- **Shell:** busybox ash is not installed. Build it from the download cache
  (`busybox-<PKG_VERSION>.tar.bz2`, check `PKG_HASH` from
  `package/utils/busybox/Makefile`): `make allnoconfig`, set `CONFIG_ASH`,
  `CONFIG_SH_IS_ASH`, `CONFIG_ASH_ECHO`, `CONFIG_ASH_PRINTF`,
  `CONFIG_ASH_TEST`, then `make busybox`. It takes about a minute, and the
  outside commands come from the host PATH.
- **Paths:** copy `lib/functions.sh` (base-files) and `lib/config/uci.sh`
  (`package/system/uci/files`, which hard-codes `/sbin/uci`) and the libubox
  `sh/jshn.sh` into scratch, and `sed` the absolute paths. Put `uci`
  (adding `-c <confdir> -t <savedir>`) and `ubus` (adding `-s <sock>`) shims
  first in PATH.
- **Mounts:** `unshare -rm` works in this sandbox if bind mounts are ever
  preferable to sed.

See also [[rpcd-reload-keeps-sessions-and-uci-deltas]].
