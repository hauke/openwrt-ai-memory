# Review memory — actions-shared-workflows

What earlier reviews of `actions-shared-workflows` worked out and this one should not have to work
out again. One line per note below; the note itself is the file it links to.

Read the lines first, then open the notes whose description matches what the
pull request touches. Add to it at the end of a review.

The rules — what earns a note, the frontmatter, when to delete one — are in
`skills/openwrt-pr-review/references/memory.md`. They are not repeated here on
purpose: this file is writable and that one is not.

## Notes

<!-- one line per note, newest anywhere: - [slug](slug.md) — type — description -->
- [toolchain-version-text-hash](toolchain-version-text-hash.md) — subsystem — since openwrt.git f866c69e9b snapshot gcc --version says toolchain-<hash>, not rNNNNN-<sha>; revision is in version.mk
- [makeflags-override-dropped-by-openwrt-make](makeflags-override-dropped-by-openwrt-make.md) — subsystem — MAKEFLAGS VAR=value is lost under package.mk/$(_SINGLE); kernel's own CC_VERSION_TEXT wins
- [shared-workflow-consumers](shared-workflow-consumers.md) — subsystem — openwrt main/25.12/24.10/23.05 call kernel.yml@main; 22.03 none
