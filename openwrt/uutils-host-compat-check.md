---
name: uutils-host-compat-check
type: tooling
description: a uutils-coreutils host claim is testable in ~1 min with the static musl release binary symlinked ahead of PATH; image recipes take fold/od/dd/tac from the host PATH; uutils rejects glued obsolete options like `fold -s2` (0.2.2 through 0.12.0) but accepts `head -1`, `od --endian big`, `-tdI`, `dd conv=sync`, `tac`, `stat -c%s`
learned: openwrt/openwrt#25410, 2026-10-04
verified: grep -n 'SetupHostCommand,\(cp\|seq\|stat\|install\)' include/prereq-build.mk; grep PKG_PROGRAMS tools/coreutils/Makefile; printf 0011 | uu/bin/fold -s2 (exit 1) vs -w2
---

**How to test a recipe under uutils.** Fetch the static build from the GitHub release
(`coreutils-<ver>-x86_64-unknown-linux-musl.tar.gz`). Check it against the asset `digest`
from `gh api repos/uutils/coreutils/releases/tags/<ver>`. Then symlink the tool names to
the multicall binary in a `bin/` dir (`ln -sf ../coreutils bin/fold`, likewise `dd od tac
stat tail tr echo head …`). Run the recipe, transcribed to plain shell, with
`PATH=<that bin>:/usr/bin`. Include `echo`: `xargs -I {} echo …` execs `/usr/bin/echo`,
which is a coreutils binary. Ubuntu 25.10 ships uutils **0.2.2**. Compare its output
byte for byte against GNU.

**Where the tools come from.** `include/prereq-build.mk` links only `cp`, `install`, `seq`
and `stat` into `staging_dir/host/bin`. `tools/coreutils` builds only `chown cp date
ginstall ln readlink realpath rmdir seq stat touch`, and only for non-Linux hosts, the SDK
or `BUILD_ALL_HOST_TOOLS`. So every other coreutils tool in a `Build/*` recipe (`fold`,
`od`, `dd`, `tac`, `tail`, `tr`, …) is the host's. uutils is an accepted host since
`67345ead6c` (on 24.10 and 25.12 too).

**What breaks and what doesn't** (measured on uutils 0.2.2 and 0.12.0):
- Rejected: an obsolete `-WIDTH` digit glued to another flag. `fold -s2` is `-s -w 2` in
  GNU (`shortopts "bsw:0::…9::"`, digit cases fall through into `case 'w'`), but uutils
  exits 1 with `unexpected argument '-2' found`.
- Accepted: bare `fold -2`, `head -1`, `od -An -N4 -tx4 --endian big`, `od -tdI`,
  `dd bs=N count=1 conv=sync`, `tac`, `stat -c%s`.

**Why such breakage is silent.** In `echo -ne "$(… | fold -s2 | …)" | dd bs=N count=1
conv=sync`, the failing command's status is lost in the command substitution. `dd
conv=sync` writes **0 bytes** on empty input (GNU and uutils alike), so the header field
simply disappears and the build stays green.

**Making it fail.** `pipefail` alone does **not** catch this, even set globally via
`.SHELLFLAGS='-e -o pipefail -c'`: an argument substitution's status is discarded (make 4.4.1,
bash 5.3, the real `Build/elx-header` define → rc 0, 62-byte header). What works: `set -o
pipefail;` at the start of the recipe line, then hoist each `$(…)` into its own assignment
chained with `&&` (`size_hex="$$(… | fold … | …)" && … && ( … ) > header`). Bash
inherits `pipefail` into the substitution, so the assignment returns fold's status, and
make stops with rc 2 and fold's error in the log. Output stays byte-identical. Nested
`$(stat …)` inside `printf` arguments needs hoisting too. The tree sets no `.SHELLFLAGS`;
the only in-tree `set -o pipefail` is local, in `include/subdir.mk` `log_make`.

No CI job runs on a uutils host or builds device images; see
[[ci-builds-one-subtarget-per-target]] and [[tools-coreutils-prereq-symlinks]].
