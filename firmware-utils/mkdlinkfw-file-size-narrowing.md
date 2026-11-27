---
name: mkdlinkfw-file-size-narrowing
type: subsystem
description: mkdlinkfw-lib narrows st_size to uint32_t before returning it to callers
learned: openwrt/firmware-utils#81, 2026-11-22
verified: >-
  git show upstream/master:src/mkdlinkfw-lib.c | nl -ba | sed -n '53,107p'; git show upstream/master:src/mkdlinkfw-lib.h | nl -ba | sed -n '69,78p'
---

`get_file_stat()` assigns `st.st_size` directly to the 32-bit
`file_info.file_size` field. `read_to_buf()` reads that many bytes.
On a 64-bit host, a sparse file of 4 GiB plus 8,000 bytes was
successfully read as an 8,000-byte input. Any file-size check after
this assignment sees only the already-narrowed size.
