---
name: dropbear-scp-host-protocol-test
type: tooling
description: Dropbear SCP builds standalone on the host and accepts a fake SSH transport via -S for destination-gate regression checks
learned: openwrt/openwrt#24668, 2026-10-27
---

Dropbear 2024.86 with the 24.10 patch series builds standalone SCP using `./configure --disable-zlib --disable-pam --enable-bundled-libtom` then `make PROGRAMS=scp MULTI=0 SCPPROGRESS=1` on the host.

`scp -S <executable> host:sample <destination>` accepts a simulated SSH process: read the initial NUL acknowledgement, send `C0644 5 sample\n`, read a NUL, send `hello\0`, then read the final NUL. This exercises the actual remote-download destination gate and sink without an SSH server. Add `-r` to test the recursive destination gate, but a C record alone does not test recursive directory handling.

Verified with the full series through `018-scp-fix-recursive-overwrite-check.patch`: ordinary new/existing-file downloads succeed, `-r` to an existing destination rejects before transport startup, and `-r` to a new destination accepts the file record.
