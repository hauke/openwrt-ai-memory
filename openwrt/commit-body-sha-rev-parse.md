---
name: commit-body-sha-rev-parse
type: tooling
description: FormalityCheck does not validate commit SHAs cited in a commit body; resolve every hex ID with `git rev-parse --verify <sha>^{commit}` — #25492 cited 63c0767f3d99 for 63c0767f3d02 (right 10-char prefix, wrong tail) and passed every check
learned: openwrt/openwrt#25492, 2026-10-04
verified: git rev-parse --verify '63c0767f3d99^{commit}' (fails) ; git rev-parse --verify '63c0767f3d02^{commit}' (resolves)
---

A commit body can reference an earlier commit by SHA ("mirroring … commit 63c0767f3d99")
that does not exist. In #25492 the first ten hex digits matched the real commit
`63c0767f3d02` and the last two were wrong. A prefix search looks right at a glance, and
GitHub's commit API returns 422 for it. FormalityCheck (Git & Commits) and the
`openwrt-ai` bot both passed it.

The check takes seconds:
`git log -1 --format=%B <sha> | grep -oE '\b[0-9a-f]{10,40}\b' | xargs -I{} sh -c 'git rev-parse --verify --quiet "{}^{commit}" >/dev/null && echo "ok {}" || echo "BAD {}"'`.
Then compare the quoted subject with `git log -1 --format=%s`. Do this for `Fixes:` *and*
for in-body references. The clone is full, so local `git` is authoritative.
