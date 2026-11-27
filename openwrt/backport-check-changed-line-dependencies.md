---
name: backport-check-changed-line-dependencies
type: tooling
description: A cherry-pick can apply cleanly to an openwrt-NN.NN branch and still be unsafe, because the changed line depends on a caller or contract that only exists on main
learned: openwrt/openwrt#24586, 2026-08-16 (corrected 2026-08-17)
verified: git merge-base --is-ancestor <dep-sha> upstream/openwrt-25.12 && echo contains || echo missing
---

Checking that a backport's files exist on the release branch and that the
surrounding lines still match is *not* a safety check. It only says the patch
applies. What decides safety is whether the thing the changed line depends on —
its caller, the argument it now reads, the helper it now calls — is also on that
branch.

The cheap check, once the dependency is identified:

```sh
for b in upstream/main upstream/openwrt-25.12 upstream/openwrt-24.10; do
    printf '%-26s ' "$b"
    git merge-base --is-ancestor <dep-sha> $b && echo contains || echo MISSING
done
```

Concretely in #24586: a one-word change from `config.hw_mode` to
`dev_config.hw_mode` applied cleanly to `openwrt-25.12`, but that branch lacks
`97e8911c9bda`, which is what makes `dev_config` non-null on the wpa_supplicant
path. On main the line is fine; on 25.12 the same line would have thrown on every
encrypted client-mode interface *on every band*, taking wifi down far more widely
than the fix helped. The blast radius was larger on the release branch than on
main, which is the opposite of the usual assumption about backports.

The habit that follows: when a diff starts dereferencing something it did not
dereference before, find the commit that guarantees it is non-null and check that
commit's branch containment.

**Prefer backporting the dependency to defensively guarding the line.** I first
suggested an optional-chain (`?.`) in the original patch here, on the grounds that
it degrades instead of aborting and keeps the cherry-pick verbatim. That was the
weaker option, for two reasons that generalise. A guard fixes only the line the PR
happens to touch, while the *sibling* dereferences the missing commit was meant to
protect stay broken — 25.12 already crashed on an unguarded `dev_config.band` in
`iface.uc`'s `sae-compat` arm, independently of the PR. And a guard written for the
release branch is dead weight on main, where it reads as a convention that no longer
applies. The maintainer's call on #24586 was to cherry-pick the dependency first;
that fixes the pre-existing breakage too.

Corollary worth checking before calling a release branch "safe today": it may
already be broken by the same missing commit, on a narrower set of configs. What the
backport then changes is the *breadth* of the failure, not its existence — which is
a different, and more honest, thing to report.

Note this is about *safety*, not about the rule in `.github/llm-review-rules.md`
that backport diffs should match upstream verbatim — a divergence found this way
is a reason to backport the dependency too, or to change the patch on main first,
not a reason to hand-edit the cherry-pick.

See also [[wifi-scripts-ucode-config-flow]].
