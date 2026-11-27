---
name: bundled-md5-buffer-alignment
type: subsystem
description: Bundled MD5 casts full-block input to a word pointer on x86 and VAX
learned: openwrt/firmware-utils#88, 2026-11-22
verified: >-
  git show upstream/master:src/md5.c | sed -n '65,87p;221,241p'
---

The x86 and VAX branch of the bundled `src/md5.c` loads four bytes at
a time by casting the input pointer to `MD5_u32plus *`. `MD5_Update`
passes full blocks from the caller directly to that code when the context
has no pending partial block. A malloc-aligned image buffer plus an offset
of `0xc6` is enough to reproduce a misaligned word load under Clang UBSan
on x86-64. The fallback reads and combines individual bytes.
