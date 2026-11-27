# Review memory — rpcd

What earlier reviews of `rpcd` worked out and this one should not have to work
out again. One line per note below; the note itself is the file it links to.

Read the lines first, then open the notes whose description matches what the
pull request touches. Add to it at the end of a review.

The rules — what earns a note, the frontmatter, when to delete one — are in
`skills/openwrt-pr-review/references/memory.md`. They are not repeated here on
purpose: this file is writable and that one is not.

## Notes

<!-- one line per note, newest anywhere: - [slug](slug.md) — type — description -->
- [rpcd-reload-keeps-sessions-and-uci-deltas](rpcd-reload-keeps-sessions-and-uci-deltas.md) — subsystem — SIGHUP reload thaws sessions and deliberately keeps uci-* delta dirs; freeze blob has no ACLs
- [rpcd-uci-savedir-external-consumer](rpcd-uci-savedir-external-consumer.md) — subsystem — packages/strongswan migrate script writes into /tmp/run/rpcd/uci-<sid>; the ubus uci API is the layout-independent route
- [rpcd-sandbox-build-and-runtime-test](rpcd-sandbox-build-and-runtime-test.md) — tooling — building rpcd+libubox/ubus/uci and busybox ash; running ubusd+rpcd and shell scripts against it as non-root
