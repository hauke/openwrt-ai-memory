---
name: git-am-standalone-kernel-patch-envelope
type: false-positive
description: git am accepts a standalone kernel patch with mail headers and no mbox From envelope
learned: openwrt/openwrt#26677, 2026-11-21
---

A standalone kernel patch with valid From:, Date: and Subject: headers can be imported with git am even when its mbox From envelope is absent. Verified with the original generic/backport-6.12/731 MT7992 WED patch from cfca1fbe6c^ against its three 6.12.116 preimage files. Git am created a commit with Lorenzo Bianconi as author and the full folded subject. The envelope provides message boundaries when patches are concatenated into a single mbox.
