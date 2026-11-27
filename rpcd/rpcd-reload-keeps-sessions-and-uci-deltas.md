---
name: rpcd-reload-keeps-sessions-and-uci-deltas
type: subsystem
description: SIGHUP reload freezes sessions and re-execs; the new process thaws them and deliberately does NOT purge /var/run/rpcd/uci-*, so staged changes survive a reload
learned: openwrt/rpcd#43, 2026-10-03
verified: sed -n '/hangup = getenv/,/rpc_session_thaw/p' main.c; git show b4649c9 --stat
---

`main.c` runs `rpc_uci_purge_savedirs()` **or** `rpc_session_thaw()`, never both.
A cold start purges every `uci-*` delta dir. A reload (`RPC_HANGUP=1`, set by
`exec_self()`) thaws sessions and leaves the delta dirs alone, so a restored
session reattaches to its pending uci changes. jow- introduced this on purpose in
`b4649c9` ("main: only purge uci savedirs if not reloading").

So whatever names a session's delta dir must be the same before and after a
thaw. A value regenerated in `rpc_session_new()` breaks this: changes are lost
and the old dir is orphaned until the next cold start.

Related facts, all checked against the tree:
- `handle_signal()` freezes only on SIGHUP and SIGUSR1. SIGTERM is not hooked, so
  a stop or sysupgrade never freezes. After SIGUSR1, procd respawns rpcd without
  `RPC_HANGUP`, so the frozen files stay until the next reload's thaw.
- Freeze writes `rpc_session_to_blob(ses, false)`: SID, timeout, expires, data
  (including `username`) and **no ACLs**. Thaw rebuilds the ACLs from the
  username's `config login`, so a test session made with `session create` +
  `session grant` comes back with no ACLs. Use `session login` instead.
- Thaw takes the SID from the file contents and accepts any 32-hex file name.
- `/etc/init.d/rpcd reload` is `procd_send_signal rpcd`, and procd's default is
  SIGHUP. It runs from every `rpcd-mod-*` postinst
  (`package/system/rpcd/Makefile`) and every LuCI package postinst (`luci.mk`),
  so reloads are routine.

See also [[rpcd-uci-savedir-external-consumer]], [[rpcd-sandbox-build-and-runtime-test]].
