---
name: pkg-release-not-bumped-on-release-branches
type: convention
description: CORRECTED — backports to openwrt-NN.NN *do* keep the upstream `PKG_RELEASE` bump (36 of 882 25.12-only commits bump one, 32 of them cherry-picks); the old "2 of 869" figure was a `git log -S` artifact, since `-S` counts occurrences and a bump does not change the count
learned: openwrt/openwrt#24762, 2026-08-20; corrected on #24767, 2026-08-21
verified: git log --oneline -G 'PKG_RELEASE:=' upstream/main..upstream/openwrt-25.12
---

**Read the correction first: use `-G`, never `-S`, for this question.**
`git log -S PKG_RELEASE` looks for a change in the *number of occurrences* of the
string. A bump from `PKG_RELEASE:=2` to `PKG_RELEASE:=3` leaves the count at one, so
`-S` cannot see it. That is where the earlier "2 of 869 25.12-only commits touch a
`PKG_RELEASE`" claim came from, and it was wrong. `-G` matches the patch text and gives
the real answer:

```sh
git log --oneline -G 'PKG_RELEASE:=' upstream/main..upstream/openwrt-25.12
```

**36** of the 882 commits in `upstream/main..upstream/openwrt-25.12` change a
`PKG_RELEASE:=` line — 34 are bumps (a `-` and a `+` line), 2 add a new package Makefile.
Of the 34 bumps, **32** carry a `(cherry picked from …)` trailer whose upstream commit
also bumped. So the convention is the opposite of what the old note said:

> **A backport keeps the upstream `PKG_RELEASE` bump, renumbered for the branch's own
> counter.** Users on a release branch only receive the rebuild if the version moves.

`3c1460a5a2` (ppp, 25.12) took `1e9da9798a`'s 2 → 3 bump verbatim; `#24767` bumps 3 → 4
because `main` reset the counter at the 2.5.3 update and went 1 → 2. The branch even
carries *dedicated* bump commits — `949e61ec65` "odhcp6c: Increase PKG_RELEASE",
`df8a0c1654` "ead: Increase PKG_RELEASE", `8b792e77c6` "xdp-tools: bump PKG_RELEASE".

What survives from the original note, because it was checked separately and is still
true:

- **Check the package's own Makefile before applying any `PKG_RELEASE` rule.**
  `package/base-files` is `PKG_RELEASE:=$(COMMITCOUNT)` (auto-derived — never ask for a
  manual bump). CORRECTED 2026-10-08 (#25724): `package/network/config/wifi-scripts`
  is no longer "`PKG_RELEASE:=1` forever" on `main`. `e21a4ef958` (2026-09-03, 1 → 2)
  and `eb8cbaeebd` (2026-10-02, 2 → 3) bumped it. Neither is on `openwrt-25.12`, which is
  still `:=1`, and 0 of its 67 25.12-only wifi-scripts commits bump it. So a wifi-scripts
  backport without a bump is fine *unless its source commit is one of those that bumped*.
  On `main` itself bumps stay rare. Only those 2 of the 46 wifi-scripts commits since
  2026-09-01 bumped (checked 2026-10-11, #25479), so a missing bump there is not a
  finding. A PR's own bump can also collide with one of them; see
  [[pr-currency-checks-against-main]].
  ```sh
  grep -n 'PKG_RELEASE' package/<area>/<pkg>/Makefile
  git log --oneline upstream/main -- package/<area>/<pkg>/Makefile
  ```
- **A maintainer may delete a bump on the way in.** #24586 carried a dedicated
  "bump PKG_RELEASE" commit added in response to the bot; hauke dropped it when merging.
  A bump in an earlier PR revision is not evidence the project wanted one.
- The bot's **Package Release Audit** is still the bot's report to make, not the
  review's. But do not now refute it by citing a release-branch exemption — there isn't
  one. Refute it, if at all, by what the upstream commit did.

The governing rule is `.github/llm-review-rules.md`: the backport diff should match
upstream. A bump upstream made must be kept; a bump upstream did not make is the
deviation.

See also [[backport-check-changed-line-dependencies]] and
[[backport-trailer-names-merged-main-sha]].
