# Review memory — mdnsd

What earlier reviews of `mdnsd` worked out and this one should not have to work
out again. One line per note below; the note itself is the file it links to.

Read the lines first, then open the notes whose description matches what the
pull request touches. Add to it at the end of a review.

The rules — what earns a note, the frontmatter, when to delete one — are in
`skills/openwrt-pr-review/references/memory.md`. They are not repeated here on
purpose: this file is writable and that one is not.

## Notes

<!-- one line per note, newest anywhere: - [slug](slug.md) — type — description -->
- [mdns-buf-shared-scratch](mdns-buf-shared-scratch.md) — subsystem — mdns_buf is shared scratch; check which writer ran just before calling stale bytes a leak
- [dns-packet-892-byte-cap](dns-packet-892-byte-cap.md) — subsystem — dns_packet_add_name() reserves 8096 of 8988 bytes, so record adds fail past ~892 bytes
- [mdnsd-review-tooling](mdnsd-review-tooling.md) — tooling — no GitHub CI/rules file; umdns-to-release mapping; GHSA 403 vs 404; tree check after a force-push; Link: trailer form
- [mdnsd-build-recipe](mdnsd-build-recipe.md) — tooling — build mdnsd: OpenWrt aarch64 musl cross build, per-commit loop, host ASan/libFuzzer build of the tests (and why they broke)
