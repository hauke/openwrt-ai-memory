---
name: issue-reference-trailer-convention
type: convention
description: When a commit fixes a GitHub issue, main's dominant form is `Fixes: https://github.com/openwrt/openwrt/issues/<N>` (66 since 2026-01, vs `Fixes: #N` 22, `Link:` 12, `Closes:` URL 8, `Closes: #N` 2); GHSA advisories are cited with `Link:` (17 since 2024, never `Ref:`)
learned: openwrt/openwrt#25479, 2026-10-11
verified: git log --since=2026-01-01 upstream/main --format=%B | grep -cE '^Fixes: https://github.com/openwrt/openwrt/issues/'
---

To ask an author to reference the issue a commit fixes, recommend
`Fixes: https://github.com/openwrt/openwrt/issues/<N>`. Counted over
`upstream/main` commit bodies since 2026-01-01 (as of 2026-10-11):

| trailer form | count |
|---|---|
| `Fixes: https://github.com/openwrt/openwrt/issues/N` | 66 |
| `Fixes: #N` | 22 |
| `Link: https://github.com/openwrt/openwrt/issues/N` | 12 |
| `Closes: https://github.com/openwrt/openwrt/issues/N` | 8 |
| `Closes: #N` | 2 |

The same `Fixes:` key is also used with `<12-char-sha> ("subject")` for the offending
commit. It is optional, not required: 31 of the last 200 wifi-scripts commits on main
carry one. A `#N` in the PR *body* only does not survive into the tree. FormalityCheck
does not ask for either.

Security advisories (counted 2026-11-04 over `upstream/main` since 2024-01-01): every
GHSA trailer is `Link: https://github.com/openwrt/<repo>/security/advisories/GHSA-…` (17:
openwrt 7, uhttpd 9, mdnsd 1) or `Fixes: https://github.com/advisories/GHSA-…` (2); none
is `Ref:`. `Ref:` is used for other things (42 times), so a `Ref:` GHSA line is cosmetic
at most. An unpublished draft GHSA returns HTTP 403 from `gh api`.
`git log upstream/main --since=2024-01-01 --format=%B | grep -E '^(Link|Fixes|Ref): .*GHSA-'`

See also [[commit-body-sha-rev-parse]].
