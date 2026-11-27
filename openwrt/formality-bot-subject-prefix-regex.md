---
name: formality-bot-subject-prefix-regex
type: false-positive
description: the formality bot's "Commit subject must start with `<package name or prefix>: `" fires on any `.` in the prefix (e.g. `scripts/ext-tools.sh:`), a form main has merged 7 times since 2025; `scripts/<file>:` without the extension passes
learned: openwrt/openwrt#25626, 2026-10-06
verified: gh api repos/openwrt/openwrt-bot-worker/contents/cloudflare-worker/src/validators.js -q .content | base64 -d | grep -n SUBJECT_PREFIX_SOURCE; git log --since=2025-01-01 --no-merges --format=%s upstream/main | grep -cE '^scripts/[^ :]*\.[a-z]+: '
---

`SUBJECT_PREFIX_SOURCE` in `openwrt-bot-worker` `cloudflare-worker/src/validators.js`
is `[a-zA-Z0-9_-]+(?:\/[a-zA-Z0-9_-]+)*: `.

- **Allowed:** path segments separated by `/` (`tools/cmake:`, `scripts/ext-tools:`)
  and chained prefixes (`scripts: ext-tools:`).
- **Rejected:** a dot anywhere in the prefix, so every `scripts/<file>.sh:` and
  `scripts/<file>.pl:` subject is flagged CRITICAL. The PR also gets the
  `not following guidelines` label.

Maintainers merge that form anyway. Checked on 2026-10-06: main has 7 since 2025,
including d0379f4a5a/4547335cc7/f8471d798e (`scripts/package-metadata.pl:`) and
ffef939ec4 (`scripts/download.pl:`), all from September 2026. So it is a bot
limitation, not a project guideline.

How to report it: say what the regex rejects and that there is precedent. Offer
`scripts/<file>:` (no extension) as the smallest rename that clears the check.
Don't present it as a guideline violation.
