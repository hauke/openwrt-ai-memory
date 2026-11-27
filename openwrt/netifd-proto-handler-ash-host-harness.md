---
name: netifd-proto-handler-ash-host-harness
type: tooling
description: A netifd proto handler (`/lib/netifd/proto/*.sh`) runs on the host under a real busybox ash. Build busybox from the dl cache (~1 min), source the script with `INCLUDE_ONLY=1`, feed config through a stubbed `json_get_vars` (the setup function declares its options `local`), and log the `json_add_*`/`proto_*` calls. Old and new trees can then be compared byte for byte.
learned: openwrt/openwrt#26427, 2026-11-04
verified: tar xjf /home/hauke/openwrt/dl/busybox-1.38.0.tar.bz2 -C $SCRATCHPAD && cd busybox-1.38.0 && make allnoconfig && for o in ASH SH_IS_ASH ASH_BASH_COMPAT ASH_ECHO ASH_PRINTF ASH_TEST FEATURE_SH_MATH; do sed -i "s/^# CONFIG_$o is not set/CONFIG_$o=y/" .config; done && yes '' | make oldconfig && make && ./busybox ash -c 'echo ok'
---

The sandbox host has no `busybox`, `dash` or `ash`, only bash. Behaviour that
depends on the shell (`eval`, quoting, globbing, `local`) should be tested on
the ash that OpenWrt ships.

**Build ash, about 1 min, 85 KB.** Unpack `busybox-<PKG_VERSION>.tar.bz2` from
the dl cache (1.38.0 on main, 2026-11). Run `make allnoconfig`, then
`sed -i 's/^# CONFIG_X is not set/CONFIG_X=y/'` for `ASH`, `SH_IS_ASH`,
`ASH_BASH_COMPAT`, `ASH_ECHO`, `ASH_PRINTF`, `ASH_TEST` and `FEATURE_SH_MATH`.
Finish with `yes '' | make oldconfig && make`. Without
`FEATURE_SH_STANDALONE`, external commands such as `seq` and `touch` run from
the host PATH, which is fine.

**Drive the real script.** Define the stubs, then run
`INCLUDE_ONLY=1 . <tree>/files/<proto>.sh`. The guard skips
`../netifd-proto.sh` and `init_proto`. Then call `proto_<name>_setup <cfg> <iface>`.
- `proto_*_setup` declares every option `local` and fills it with
  `json_get_vars`. Variables set before the call are therefore shadowed. Stub
  `json_get_vars() { for v in "$@"; do eval "$v=\"\$T_$v\""; done; }` and pass
  the config as `T_<option>`.
- Make each `json_add_string`/`json_add_int`/`proto_add_*` stub append
  `name=[value] extra=[$3]` to a log. Diffing the old and new logs then proves
  that netifd-facing behaviour is unchanged. `extra=` also shows word-splitting
  of unquoted `$(…)` arguments.
- Run it from an empty scratch cwd. netifd `fchdir()`s into the proto directory
  (`main.c`, `proc->dir_fd`), so an unquoted `*` in a value globs against
  whatever files are in the cwd.
- To reach paths that test `/proc/...` (MAP-T checks
  `/proc/net/nat46/control`), `sed` a scratch path into a *copy* of the script.

**Helper binaries** like `mapcalc` link libubox and libubus. Build
`repos/libubox` with cmake (`-DBUILD_LUA=OFF -DBUILD_EXAMPLES=OFF`, install to a
prefix). In `repos/ubus` run `make ubus`, with `-DCMAKE_C_FLAGS=-I$P/include`
and `-L$P/lib` linker flags. Then use
`gcc -fsanitize=address,undefined -I$P/include -I<repos/ubus>`, and set
`LD_LIBRARY_PATH` to the ubus build dir and `$P/lib`. Without a ubusd,
`ubus_connect()` returns NULL and the program carries on with an empty dump.

Used for [[map-mapcalc-eval-surface]]. Sibling host harnesses:
[[nvram-userspace-host-test]], [[dropbear-scp-host-protocol-test]].
