---
name: github-code-search-default-branch-only
type: tooling
description: GitHub code search (`gh api search/code`) indexes only a repo's default branch, so "no consumer in the openwrt org" says nothing about luci/packages `openwrt-NN.NN`; grep the branch tarball instead (~15 MB each, seconds)
learned: openwrt/openwrt#25608, 2026-10-06
verified: gh api -X GET search/code -f q='repo:openwrt/packages dcstad' -q .total_count   # 0, yet net/dcstad/ exists on packages openwrt-25.12 (not on master)
---

`gh api -X GET search/code -f q='… org:openwrt'` searches **only the default branch**
(`master` for packages and luci). Checked on 2026-10-06:
- `repo:openwrt/packages dcstad` returned 0 hits, although `net/dcstad/Makefile`
  exists on packages `openwrt-25.12` (removed on master).
- The control, `repo:openwrt/packages "rpcd/uci-"`, found the master-only strongswan
  script.

So when a backport changes an interface that feed packages consume (runtime paths, ubus
methods, installed headers), an org-wide code search proves nothing about the release
branch, in either direction. A hit on master may be absent on 25.12, and a 25.12-only
user is invisible. Grep the branch itself:

```sh
cd "$SCRATCHPAD" && for r in luci packages; do
  gh api "repos/openwrt/$r/tarball/openwrt-25.12" > $r.tgz
  mkdir -p $r && tar xzf $r.tgz -C $r --strip-components=1
done
rg -n -e '<pattern>' luci packages
```

Each tarball is about 15 MB and downloads in seconds. The openwrt tree itself needs
none of this, because `git grep <pattern> upstream/openwrt-25.12` works locally.

See also [[rpcd-bump-checks]], [[backport-check-changed-line-dependencies]].
