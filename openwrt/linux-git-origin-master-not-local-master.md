---
name: linux-git-origin-master-not-local-master
type: tooling
description: The mounted linux.git's local `refs/heads/master` lags its `refs/remotes/origin/master` by weeks, so `merge-base --is-ancestor <sha> master` reports a false "not upstream"; use origin/master, and the merge that carried a commit in names the target release before any tag exists; lore thread mboxes (`<list>/<msgid>/t.mbox.gz`) are reachable even though the lore web UI and search are 403
learned: openwrt/openwrt#23455, 2026-08-30; linux-next section #24735, 2026-09-29; lore mbox + patchwork.kernel.org #25247, 2026-10-08
verified: git --git-dir=$HARNESS/linux.git log -1 --format='%cd' master vs. origin/master  # Jul 25 vs Aug 29 2026
---

`$HARNESS/linux.git` has both a checked-out-style `refs/heads/master` and the real
`refs/remotes/origin/master`, and **only the latter is current**. On #23455 they were
five weeks apart (local `3dab139d4795`, 2026-07-25 = v7.2 era; `origin/master`
`08dbfad3f504`, 2026-08-29 = v7.3 merge window). Consequences:

- `git merge-base --is-ancestor <sha> master` answers **no** for a commit that is in
  Linus' tree. Always name `origin/master`.
- `git tag --contains <sha>` returning nothing means only "not in a tagged release",
  which for a merge-window commit is expected and not a finding.
- `git for-each-ref --contains <sha>` is the quick disambiguator: it lists
  `refs/remotes/origin/master` for a commit local `master` does not have.

## Settling "this will ship in vX.Y" before the tag exists

A backport filename tagged `v7.3` while the newest tag is `v7.2.2` is checkable, and
the check is better evidence than a tag would be — it names the maintainer tree:

```sh
git --git-dir=$LINUX_GIT log --ancestry-path --merges --oneline <sha>..origin/master | tail -3
# -> 7cc2726d4847 Merge tag 'leds-next-7.3' of git://.../lee/leds
```

The last entries of that ancestry path are the merges that carried the commit into
mainline; the subsystem one (`Merge tag '<subsys>-next-<ver>'`) states the release
outright. On #23455 that turned "eight patches claim v7.3, no tag exists" into a
verified fact in one command. `git log -1 --format=fuller <sha>` alongside it shows
the committer (the subsystem maintainer) and the `Link:`/`Signed-off-by:` the merged
form carries — which is also how you tell a patch was taken post-merge rather than
from the mailing-list posting.

## lore.kernel.org: thread mboxes work, the web UI does not

Both `curl` (any user-agent) and `WebFetch` get the Anubis "Making sure you're not a
bot!" JS challenge or a plain 403 from lore's HTML pages and from its search. That
includes `?q=…&x=A`, the Atom form. `b4` goes to the same host, so it is out too.

**CORRECTED (#25247, 2026-10-08): the per-thread mbox endpoint is not blocked.**
`curl -s -o t.mbox.gz https://lore.kernel.org/<list>/<msgid>/t.mbox.gz` returned 200
for both `netdev` threads tried. Each came back as the whole thread, gzip-compressed.
`python3 -I` with `mailbox.mbox` reads it. Put each download in its own directory.

This is how to read the replies to a series, e.g. a maintainer explaining why one
patch was not applied. It needs the Message-ID, which patchwork's `msgid` field or a
commit's `Link: https://patch.msgid.link/<msgid>` supplies.

**For netdev and linux-mediatek, use patchwork.kernel.org, not ozlabs.** Search with
`https://patchwork.kernel.org/api/patches/?project=netdevbpf&q=<subject words>&since=<ISO>&before=<ISO>`.
That returns state (accepted / changes-requested / rfc / superseded), `msgid` and `id`.
`/api/patches/<id>/comments/` does record list replies: Paolo Abeni's on 14572999
shows up. So "0 comments" there agrees with an empty lore thread. An RFC revert of
an applied patch shows up with state `rfc`.

**patchwork.ozlabs.org is the way in, and it works.** Its REST API takes the
Message-ID straight off a lore URL and hands back an mbox with the full patch
(#24800, 2026-09-15):

```sh
curl -sS "https://patchwork.ozlabs.org/api/patches/?project=netfilter-devel&msgid=<msgid>"
curl -sS -L "http://patchwork.ozlabs.org/project/<list>/patch/<msgid>/mbox/"
```

`project=` is the patchwork `link_name` (`netfilter-devel`, `linux-wireless`, …), and the
`msgid` needs its `@` percent-encoded in the query. That settles "was it posted, at which
revision, and what exactly does it change".

**Whether it has been *applied* is a git question**: fetch the subsystem tree directly
into the scratch repo — `git fetch https://git.kernel.org/pub/scm/linux/kernel/git/netfilter/nf.git
'refs/heads/main:refs/heads/nf-main'` is seconds with the linux.git alternates and lets
you `log --grep` for the subject. git.kernel.org is *not* blocked; only the lore web UI
is. The linux.git mount still answers everything about merged history.

## A linux-next-only SHA (a `vN+1` backport before the merge window)

linux.git mounts no linux-next, so `cat-file` on such a SHA just fails. Two traps and
the checks that worked on #24735 (2026-09-29):

- **`gh api repos/torvalds/linux/commits/<sha>` succeeds for a linux-next commit** —
  GitHub resolves SHAs across the whole fork network. It proves nothing about
  mainline. `gh api repos/torvalds/linux/compare/<sha>...master -q .status` does:
  `ahead`/`identical` = merged, `diverged` = not in Linus' tree.
- git.kernel.org cgit is reachable: `.../next/linux-next.git/patch/?id=<sha>` gives
  the upstream patch to diff against, and `.../linux-next.git/log/<path>` lists the
  commit's neighbours — the quickest way to see which *parent* a backport skipped
  (and hence why its context lines legitimately differ from upstream's hunk).
