---
name: backport-trailer-names-merged-main-sha
type: convention
description: OpenWrt rewrites a commit when it merges it (adds `Link:` + maintainer `Signed-off-by`, often a rewritten body), so the SHA on main is never the contributor's PR-branch SHA and a backport must copy main's post-merge commit, not the one it was submitted as
learned: openwrt/openwrt#24701, 2026-08-20; blank-line measurement added on openwrt/openwrt#25558, 2026-10-04; post-merge case + lookup on #25505, 2026-10-04; lagging-clone trap on #25654, 2026-10-07
verified: git merge-base --is-ancestor <trailer-sha> upstream/main; git log -500 --format=%B upstream/main | grep -c 'Link: https://github.com/openwrt/openwrt/pull/'
---

A commit does not land on `main` in the shape it was submitted. Of the last 500
commits on `main`, **397 carry a `Link: https://github.com/openwrt/openwrt/pull/NNNN`
trailer** and **316 have more than one `Signed-off-by`** — both are added by the
maintainer at merge time, so the merged commit is a *different object* from the head
of the contributor's branch. The message body itself is fair game too: for #24700
Hauke replaced a two-line "for changes, see <release notes URL>" body with a
32-entry CVE list, a note on which of them reach OpenWrt's build configuration, and
a paragraph on a behaviour change (OCSP responder authorisation) that can break a
working setup.

Two consequences when a backport PR is opened *before* its `main` PR is merged, which
is common:

- Its `(cherry picked from commit <sha>)` names the fork-branch head, which is not in
  `openwrt/openwrt` at all and never will be. `git merge-base --is-ancestor` answers
  false for it and true for the real one. #24701 named `6bd6eb4a` (head of
  `sanderpqr/openwrt:wolfssl592`) where `main` took the change as `c84523a6b6`.
- Its message is the pre-merge draft, so the backport silently drops whatever the
  maintainer added — on a release branch that is usually the part that justifies
  taking the change at all.

Both are one command to fix, and the diff is unaffected:

```sh
git checkout -B <branch> upstream/openwrt-NN.NN
git cherry-pick -x <merged-main-sha>
```

The shape it produces is what the branch already uses — `openwrt-25.12`'s wolfSSL
backports `da8b65de46` and `06af2e2e49` both carry the upstream body verbatim,
including the `main` maintainer's `Link:` and `Signed-off-by`, above a
`(cherry picked from …)` naming the merged `main` SHA.

**Measured on `openwrt-25.12` (2026-08-21), so the deviation is quantifiable rather
than a matter of taste:**

- 808 commits carry a `(cherry picked from commit …)` trailer. **802** have it at the
  *end* of the message, followed only by further trailers. The 6 exceptions are all
  multi-line `[ adapted … ]` notes. **Zero** place it between the subject and the body —
  which is what a hand-written message tends to produce, and what #24767 did.
- Of the 637 whose upstream commit carried a `Link: …/pull/NNNN` trailer, **635** keep
  that line. Dropping the upstream `Link:` and the merging maintainer's
  `Signed-off-by:` is a real deviation, not a stylistic choice.
- A naive `body.startswith(upstream_body)` test flags ~299 as "altered" and is
  misleading: those are the normal case where the maintainer *inserted* the cherry-pick
  line and the backport `Link:` **above** their own pre-existing sign-off (they signed
  both the `main` commit and the backport). `21945f8774`, `bd36bf56f7` and `d0d5556fcc`
  are that shape. Compare trailer *presence*, not prefix equality.

```sh
git log --format='%H%x01%B%x02' upstream/main..upstream/openwrt-25.12   # then split on \x02
```

A second `Link:` naming the *backport* PR is common but not required: of the 811
cherry-picked commits on `openwrt-25.12`, **401** carry two `Link: …/pull/NNNN` trailers
(upstream PR + backport PR), 288 carry only the upstream one and 122 none. It is normally
added by the maintainer at merge time, so its absence in a submitted backport is not a
deviation — unlike a *dropped upstream* `Link:`, which is.

**What may follow the cherry-pick line** (same 2026-08-22 measurement, 812 commits on
`openwrt-25.12` carrying the trailer): 454 have something after it — **438** are further
trailers (normally the backporter's `Signed-off-by:`), **13** are `[ … ]` bracket notes,
and **3** are free prose, all one-liners (`0ff617f1f639` "Manually resolved merge
conflicts.", `c6e3984e0552`, `80d9abb3f7a4`). The other 358 end at the trailer with
nothing after, so a *missing* backporter sign-off is unremarkable — especially when the
backporter is the original author and their sign-off is already in the body. A
multi-line prose paragraph there is the deviation: the branch's form for a backport-local
change is the `[ … ]` bracket note, and prose after the trailer gets split by the
maintainer's own `Signed-off-by:` at merge time.

**No blank line before the cherry-pick line** (measured 2026-10-04, openwrt/openwrt#25558).
871 of the 891 `(cherry picked from …)` lines on `openwrt-25.12` follow the previous
trailer directly, which is what `-x` produces. A blank line before it, together with a
missing upstream `Link:`, is the signature of a trailer typed by hand. That PR dropped
`main`'s `Link:` + maintainer `Signed-off-by:`, while all five earlier openssl bump
backports (`7ac5eaf362`, `c957f2732e`, `7118a5b5ee`, `90b8ed725a`, `c9e33c7467`) kept them.

While there: `Fixes:` on `main` is 12-char in 156 of the 221 trailers in the last 3000
commits (40-char appears 9 times), so expanding the abbreviation during a pick is a
second, smaller divergence from the upstream text.

So: resolve every trailer SHA against `main`, and when the source PR merged after the
backport was opened, diff the two messages rather than only the two diffs.

**It also happens when the backport is opened *after* the merge** (openwrt/openwrt#25505,
2026-10-04). `main` had merged #25303 as `3ee349d4c6e4` on 2026-09-28. The backport opened on
2026-09-30 still named `e20eb759` and dropped `Link:` + the maintainer's `Signed-off-by:`.
`e20eb759` was the author's own pre-merge branch head, which `gh api repos/openwrt/openwrt/commits/<sha>`
still resolves through the fork network, though local git does not. Its fresh author date
(2026-09-30 against `main`'s 2026-09-24) showed the commit had been re-created by hand. Two
commands find the merged SHA:
`gh pr view <main-PR> --repo openwrt/openwrt --json mergeCommit -q .mergeCommit.oid` and
`git log --format='%H %s' upstream/main --grep='<subject>'`.
The `openwrt-ai` reviewer's remedy for this case ("not on main … land it on main first") is
wrong: the change *is* on `main`, under the merged SHA, and here that SHA was an ancestor of the
very `main` revision the bot cited. The fix is a re-pick of the merged SHA, not a new `main` PR.
See also [[cherry-pick-source-may-be-reverted]] (the SHA is on `main` but reverted) and
[[backport-preserves-upstream-author]].

**The local clone's `upstream/main` can lag GitHub, so "unknown revision" proves nothing.**
On #25654 (2026-10-07) the trailer named `26410f4160`, which `main` had merged about 30 h
earlier. Local git answered `fatal: … unknown revision`, which is the same symptom as a
fork-branch SHA. `gh pr view <main-PR> --json mergeCommit` returned that very SHA, and
`gh api repos/openwrt/openwrt/compare/<sha>...main --jq .status` returned `ahead` with
`behind_by` 0, so it was an ancestor. Settle the question through the API before calling a
trailer SHA unmerged. Never fetch into the shared clone. When the pick source is not local,
`merge-tree --merge-base` cannot simulate the pick. Instead, fetch the three versions of the
file with `gh api 'repos/openwrt/openwrt/contents/<path>?ref=<sha>' -q .content | base64 -d`
(source, its parent, branch tip) and run `git merge-file -p`.

**The harness clone's `upstream/main` can predate a just-merged source** (#25655,
2026-10-07). The clone's `main` stopped at 2026-10-05 22:16. The source `11632ebe04cd` merged
at 23:37, so `git merge-base` failed with "Not a valid commit name". The fix is a scratch bare
repo that borrows the read-only clone's objects:
`git init --bare $SCRATCHPAD/ow.git && echo <clone>/.git/objects > $SCRATCHPAD/ow.git/objects/info/alternates && git -C $SCRATCHPAD/ow.git fetch https://github.com/openwrt/openwrt.git main:refs/heads/main openwrt-25.12:refs/heads/openwrt-25.12`
takes about 1.5 s. `gh pr view <main-PR> --json mergeCommit` names the SHA to expect first.

**A 25.12-only fix with no `main` counterpart takes no cherry-pick trailer at all.**
Of the 876 commits on `openwrt-25.12` carrying `(cherry picked from …)` (measured
2026-09-26, openwrt/openwrt#25206), **none** names a Linux SHA: 870 resolve in the
OpenWrt clone and the other 6 are unmerged PR-branch SHAs. Branch-only kernel fixes
such as `84484e5198` ("kernel: fix mt7915e boot crash") and `7114f29fe2` carry no
trailer and cite upstream in the body or a `Link:`. A trailer naming a
Linux commit is therefore a deviation, and it is also what makes the formality bot
emit "Could not fetch upstream commit … (HTTP 422)". Check a SHA with
`git --git-dir=$LINUX_GIT cat-file -e <sha>^{commit}`.

The same holds for a **25.12 bump that tracks a project repo's own `openwrt-25.12`
branch**: "update to Git openwrt-25.12 (…)" or "update to 25.12 Git HEAD (…)" for
libubox, odhcpd, odhcp6c or netifd. The pin differs from `main`'s, so there is no
`main` commit to pick. All 13 such commits on the branch (checked 2026-11-04 on #26429)
carry no trailer. The bot's CRITICAL "must contain '(cherry picked from commit …)'" is a
false positive there, and `[allow cherry-pick]` in the PR description overrides it.
Check with
`git log --format=%h upstream/main..upstream/openwrt-25.12 -i --grep='update to Git openwrt-25.12' --grep='update to 25.12'`.
