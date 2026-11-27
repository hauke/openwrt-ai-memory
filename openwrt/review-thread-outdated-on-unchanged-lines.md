---
name: review-thread-outdated-on-unchanged-lines
type: tooling
description: GraphQL reports `isOutdated: true` for an inline comment anchored to a line outside every diff hunk even with no push after it, so on such threads "outdated" says nothing about whether the point was addressed; tell them apart by an empty REST `diff_hunk` and `commit_id == original_commit_id == headRefOid`
learned: openwrt/openwrt#26426, 2026-11-04
verified: gh api repos/openwrt/openwrt/pulls/<N>/comments --paginate --slurp | jq '.[][] | {line, commit_id, original_commit_id, hunk: (.diff_hunk|length)}'
---

GitHub lets a reviewer comment on any line of a changed file, not only on lines
inside a hunk. Such a comment comes back from the `reviewThreads` GraphQL query with
`isOutdated: true` straight away. On #26426 both of a reviewer's threads were
`isOutdated: true` and `isResolved: false`. Yet the timeline had no
`head_ref_force_pushed`, both comments carried `commit_id == original_commit_id ==`
the head SHA, `position: 1`, and an **empty `diff_hunk`**. The code under them was
unchanged, and both bugs still reproduced on the head.

How to read thread state:
- An empty `diff_hunk` plus `commit_id` equal to the current `headRefOid` means
  the comment sits on an unchanged line. Treat it as open, whatever `isOutdated` says.
- Only a non-empty hunk whose `original_commit_id` is older than the head is the
  "line moved under it" case that `gather.md` describes.

These off-hunk comments usually report pre-existing bugs next to the change. Verify
them on the head rather than assuming the PR dealt with them.
