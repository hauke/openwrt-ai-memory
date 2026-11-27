---
name: mdnsd-review-tooling
type: tooling
description: mdnsd has no GitHub CI or llm-review-rules; how to map umdns to OpenWrt releases and tell an unpublished GHSA from a missing one
learned: openwrt/mdnsd#37, 2026-10-04
verified: git ls-tree -r --name-only upstream/master | grep -E '^\.github|gitlab'
---

- mdnsd has no `.github/` directory on master (no workflows, no
  `llm-review-rules.md`), only `.gitlab-ci.yml`. `gh pr checks` printing
  "no checks reported" is normal, not a CI failure.
- Which umdns each OpenWrt branch ships (the openwrt sibling checkout has the
  release branches as `upstream/openwrt-NN.NN`):
  `git -C <repos>/openwrt show upstream/openwrt-24.10:package/network/services/umdns/Makefile | grep PKG_SOURCE_VERSION`,
  then `git merge-base --is-ancestor <fixes-sha> <that-sha>` in the mdnsd clone
  to decide whether a fix needs backporting there.
- Repository security advisories with the harness token: a *published* GHSA is
  readable via `gh api repos/<owner>/<repo>/security-advisories/<id>`; an
  existing but unpublished one returns **403** ("must have the repository
  security advisories scope"); a non-existent ID returns **404**. Compare
  against a made-up ID before concluding anything. `gh api advisories/<id>`
  (global DB) is 404 for unpublished ones too.
- Re-review after a force-push: the range-diff shows message changes, but
  only the trees prove the code is the same. Compare each commit's tree with
  its old counterpart:
  `paste <(git rev-list --reverse <base>..<old>) <(git rev-list --reverse <base>..<new>) | while read o n; do [ "$(git rev-parse $o^{tree})" = "$(git rev-parse $n^{tree})" ] || echo "$o $n differ"; done`
  (if the commit counts differ, pair only the commits that correspond). If
  every tree is identical, earlier build and test results still hold.
- `Link: https://github.com/openwrt/mdnsd/pull/<N>` directly before the
  committer's `Signed-off-by` is the existing mdnsd form (`dbee550`: author
  SoB, Link, committer SoB). A PR whose commits gain this trailer in a
  force-push is following it, not breaking the trailer order.

How to build and compile-check mdnsd here: [[mdnsd-build-recipe]].
