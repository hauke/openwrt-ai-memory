---
name: ucode-fs-flush-runtime-check
type: subsystem
description: fs.file and fs.proc flush share one helper; buffered /dev/full writes exercise the actual fflush failure path
learned: openwrt/openwrt#25432, 2026-10-27
verified: git -C /home/hauke/openwrt/openwrt-harness/harness/repos/ucode show 3f64c808:lib/fs.c
---

At ucode 3f64c808, `uc_fs_flush()` (fs.file) and `uc_fs_pflush()` (fs.proc)
both call `uc_fs_flush_common()`. Upstream afe4be60628a changes its failure
check from `fflush(*fp) != EOF` to `== EOF`.

Runtime A/B against the pinned source with OpenWrt patch 100 applied confirmed:
regular-file and popen pipe success return null before the fix and true after;
open `/dev/full` for writing, write a short buffered string, then flush returns
true before and null with ENOSPC after. Closed handles return null with EBADF
on both versions. Testing only a closed descriptor misses the changed fflush
branch because the helper rejects it earlier.

A host build with FS_SUPPORT=ON and other modules off works with json-c;
this old source needed `-Wno-error=discarded-qualifiers` under the current host
compiler for unrelated compiler.c/lib.c warnings. Invoke the built interpreter
with `-L <build-dir>` to load its fs.so.
