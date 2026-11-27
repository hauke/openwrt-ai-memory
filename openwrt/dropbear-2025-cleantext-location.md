---
name: dropbear-2025-cleantext-location
type: subsystem
description: Dropbear 2025.89 client cleantext lives in cli-session.c and already uses the correct printable-ASCII conjunction
learned: openwrt/openwrt#26219, 2026-10-29
verified: tar -xOf /home/hauke/openwrt/dl/dropbear-2025.89.tar.bz2 dropbear-2025.89/src/cli-session.c | sed -n '/void cleantext(/,+23p'
---

Dropbear 2025.89 defines the client `cleantext(char *)` in `src/cli-session.c`, with `(c >= ' ' && c <= '~')`, allowing newline/tab separately. Upstream commit 08729e21aef920b68e027bfff36f4bf3bd570ebf changes two sanitizers, in dbutil.c and progressmeter.c. The dbutil.c hunk is unnecessary when backporting to 2025.89: the client sanitizer has not moved there, and its range test is already correct. The newly added progressmeter.c sanitizer does need the conjunction fix.

Verified against the cached original tarball, the upstream commit, and the fully assembled OpenWrt patch series.
